The entity/resource model definition YAML is used by the test data generator tool to understand and generate all of the entities for which the metrics/logs/traces data is generated. The YAML file consists of a list of entity definitions and each item in the list describes the type of entity to be generated. A live example is available [here](https://github.com/cisco-open/test-telemetry-generator/blob/master/example-definitions/entity-definition.yaml).

In the definition of each entity the following fields must be provided:
| Field | Description |
| :---- | :---------- |
| name | Type of the entity to be defined. |
| count | The number of entities of this type to be generated. |
| attributes | List of key-value pairs in the format <ATTRIBUTE_NAME, VALUE_EXPRESSION> where each pair defines an attribute to be sent for the specified entity type and an expression for the value that should be evaluated to generate the value for that attribute. See [Attribute Value Expressions](#attribute-value-expressions). |

Other than the above mandatory fields, the following fields can also be defined for each entity:
| Field | Description |
| :---- | :---------- |
| childrenDistribution | Used to define a parent-child type relationship between two entity types. You define the relationship on the parent entity as a list of key-value pairs in the format <CHILD_TYPE, DISTRIBUTION_EXPRESSION> where each pair defines a child type and an expression that should be evaluated for each parent entity to obtain the number of child type entities to be mapped as its children. See [Children Distribution Expressions](#children-distribution-expressions). |
| attributeOperations | List of expressions that should be evaluated to perform certain operations for all entities of the defined type. For example, copying attributes from parent entities. See [Attribute Operation Expressions](#attribute-operation-expressions). |
| runtimeModifications | List of entity ADD, REMOVE or CHURN operations that should be performed when the data generation is in progress. See [Runtime Modifications](#runtime-modifications). |


***


## Attribute Value Expressions

In the OpenTelemetry model, the resource section is composed of the attributes for that entity/resource. In our model definition, we define each entity type and then we also specify the number of such entities to be generated. For example, we can say there's an entity type cluster and we want to have 5 clusters sending some telemetry data. Now each of these clusters will have the same set of attributes but the values must be different. To handle this in a succinct manner, instead of just providing hardcoded values for each entity type, we use expressions that are evaluated at runtime. These expressions leverage a variety of methods we have defined and listed below and use the [Jakarta Expression Language](https://jakarta.ee/specifications/expression-language/4.0/jakarta-expression-language-spec-4.0.html) for evaluation.
Each of the following methods available are deterministic, i.e. every time you trigger them in a new JVM process, they will result in the same values.
| Method Name | Return Type | Description |
| :---------- | :---------- | :---------- |
| counter(String INPUT) | String   | Returns the INPUT string prefixed to a counter value. The counter is stateful and is linked to the input string. For example, count("cluster-name-") would return cluster-name-1, cluster-name-2, cluster-name-3 and so on for subsequent calls. |
| UUIDFromStringCounter(String INPUT) | String | Returns a type 3 UUID based on the counter of the INPUT string. So a call to this method with "entity" means UUID is generated with the value "entity1" and a subsequent call would result in the UUID being generated using "entity2" and so on. This ensures that the UUIDs are generated in sequence and are deterministic. |
| roundRobin([String VAL1, String VAL2, ...]) | String | Returns one of the strings provided in the input list in a sequential and stateful manner. Returns VAL1, VAL2, VAL3 and so on for each subsequent call. |
| alphanumericSequence(String INPUT) | String | Returns the next alphanumeric string derived from the INPUT in a stateful manner. The next alphanumeric string means the rightmost character is incremented to the next character in the sequence. For example, alphanumericSequence("abc8") → "abc8" and next calls return "abc9", "abca", "abcb" and so on. |
| alphanumericSequenceFromEnv() | String | There might be cases where you want to set the starting string for the alphanumeric sequence yourself. To handle this use case, this expression method obtains the string stored in environment variable/system property for the ENV_ALPHANUMERIC key. This value is used as the seed value for the alphanumericSequence call. |
| IPv4Sequence(String START_IP) | String | Returns the next IPv4 address derived from the START_IP in a stateful manner. The next IPv4 address means the rightmost possible octet is incremented. For example, IPv4Sequence("128.10.114.254") → "128.10.114.254" and next calls return "128.10.114.255", "128.10.115.1", "128.10.115.2" |
| getLong(String EXPRESSION) | Long | An arithmetic expression is specified along with the count() method call, which always returns the value from a counter in the context of a specific attribute. For example, getLong("count() * 3 + 1") → 4 and next calls return 7, 10, 13 and so on. Obviously, you may omit the arithmetic expression and just use count() inside the getLong() call. |
| getDouble(String EXPRESSION) | Double | An arithmetic expression is specified along with the count() method call, which always returns the value from a counter in the context of a specific attribute. Works exactly like getLong method except that it returns double values. For example, getDouble("count() / 4") → 0.25 and next calls return 0.5, 0.75, 1.0 and so on. |
| getBoolean(String EXPRESSION) | Boolean | An arithmetic expression is specified along with count() method call, which whenever the expression evaluates to 0 returns false and true in all other cases. For example, getBoolean("count() % 2") → false and next calls return true, false, true and so on. |

These methods can be used separately or can also be combined to create fairly realistic attribute values. For example:
* **Attribute name**: aws.instance.id  
**Value Expression**: _alphanumericSequence("ia1").concat("-").concat(alphanumericSequence("bims1tec7"))_  
**Values in sequence**: ia1-bims1tec7, ia2-bims1tec8, ia3-bims1tec9, ia4-bims1teca
* **Attribute name**: host.filesystem.mount_point  
**Value Expression**: _counter("/dev/sda")_  
**Values in sequence**: /dev/sda1, /dev/sda2, /dev/sda3

For attributes values of List and Map types, you can use the same expressions and specify literal attribute value. For example:
* List → _'[ counter("abc"), IPv4Sequence("10.10.111.1"), "xyz", getLong("count() * 2") ]'_  
The lists generated on subsequent calls are: ["abc1", "10.10.111.1", "xyz", 2 ], ["abc2", "10.10.111.2", "xyz", 4], ["abc3", "10.10.111.3", "xyz", 6] and so on.
* Map → _{"app": alphanumericSequence("svc-vodka"), "ip": IPv4Sequence("10.10.111.1"), "version": roundRobin(["latest", "22.5.0-142"])}_  
The maps generated on subsequent calls are: {"app": "svc-vodka", "ip": "10.10.111.1", "version": "latest"}, {"app": "svc-vodkb", "ip": "10.10.111.2", "version": "22.5.0-142"}, {"app": "svc-vodkc", "ip": "10.10.111.3", "version": "latest"} and so on.


***


## Children Distribution Expressions

In the entity model, we may want to express a parent-child relationship between some entities. This is primarily useful when you want to copy the attributes of the parent entity types into the child entity types without defining them separately for each of them and then having to make the changes everywhere in case there is a need to change them at a later time. It can also be useful to express these relationships in case the platform where you are sending the data also has the parent-child entity relationships and you want a similar representation in the tool to have some parallels.

In our telemetry generator, such relationships are defined on the parent entity type and in each entry we describe one child entity type. For example, we want to have a relationship between a node and a pod. However, in the entity model we have let's say 5 nodes and 25 pods. Although a simple mapping wherein each node gets 5 pods is easy to do but it may not be as simple every time and you may want a different number of child entities for each parent entity. This is also handled via an expression method which looks like this:  
`int distribution(int BASE_VALUE, int EVERY_OTHER_INDEX, int MORE_VALUE)`  
The int value returned for each call of this method signifies the number of child entities to be mapped with each parent. The input parameters are defined as follows:  
* The BASE_VALUE is the number of child entities that should be assigned to all the parent entities. This must be greater than 0. 
* EVERY_OTHER_INDEX is a 1-based index value representing every Nth entity. For example, 3 here would mean every 3rd parent entity.
* MORE_VALUE is the extra number of child entities that should be mapped to only the parent entities identified by EVERY_OTHER_INDEX.

Let's look at this using an example definition:  
`name: node `  
`count: 3 `  
`childrenDistribution: `  
&nbsp;&nbsp;&nbsp;&nbsp;`pod: 'distribution(2, 2, 3)'`  
In this example, we have specified that every node should get 2 pods and every 2nd node should get extra 3 pods. As a result, the pod count for each of the nodes in order would be:  
node1 - 2 pods  
node2 - 5 pods  
node3 - 2 pods  

Obviously, pod must be a defined entity in the model and the count of pods defined is also considered. In the above example, the distribution expression mapped 9 pods in total. If the count of pods in the definition file is set to be more than 9, all the remaining unmapped child entities (pods) are mapped to the last parent (node3). On the other hand, if the number of pods defined is less than 9, this results in a many-many mapping as follows:  
Consider pod count = 5. In this case, the same distribution expression results in the following mapping:  
node1 - pod1, pod2  
node2 - pod3, pod4, pod5, pod1, pod2  
node3 - pod3, pod4  
After the child entities run out, the expression starts picking the child entities from the beginning again. In all the mapping operations, the entities are picked in order so that the mapping is always deterministic.


***


## Attribute Operation Expressions

This is the section in the entity definition which allows you to perform attribute operations like copy from the parent to the child entities. Since this has to be performed after the rest of the model is generated internally including the parent-child types mapping, it is defined in a separate section for each entity. As of now we have the following two methods available:
| Method Name | Description |
| :---------- | :---------- |
| copyFromParent(String PARENT_TYPE, String ATTRIBUTE_KEY) | To copy an attribute key-value from a parent entity type to the current (child) entity type. |
| modifyFromParent(String PARENT_TYPE, String PARENT_ATTR_KEY, String TARGET_ATTRIBUTE, String SUFFIX_EXPRESSION)  | Get the value of PARENT_ATTR_KEY attribute from PARENT_TYPE, evaluate the SUFFIX_EXPRESSION and append the value to attribute value and set it as the value for TARGET_ATTRIBUTE in the current entity type. |

In both of the above expressions, the PARENT_TYPE specified must be the immediate parent of the current entity, that is, the PARENT_TYPE must have the current entity as its defined child in the childrenDistribution. An example:  
`name: pod `  
`count: 75 `  
`attributeOperations: `  
&nbsp;&nbsp;&nbsp;&nbsp;`-'copyFromParent("node", "cluster.name")'`  
&nbsp;&nbsp;&nbsp;&nbsp;`-'modifyFromParent("node", "cluster.name", "pod.name", "counter(\"-pod-\")")'`  
In the above example, node entity type is the immediate parent of the pod entity type. _copyFromParent_ method copies the node's cluster.name attribute value to the pod. Whereas, _modifyFromParent_ takes the attribute value in node's cluster.name appends "-pod-1" ("-pod-2", "-pod-3" and so on) as a suffix and sets it as the attribute value in pod's "pod.name" field.


***


## Runtime Modifications

In real telemetry use cases, there are scenarios where an entity may become unavailable and other entities may have to be spun up in its place. This is called resource churn. For example a pod crashing and then Kubernetes bringing up a different pod for reconciling the desired state. By default, the telemetry data generator defines all the entities at the start and all the metrics/logs/traces data is posted against those entities. The optional runtime modifications section allows you to define scenarios where entities are added, removed or churned. The following fields are available to define each runtime modification for an entity type:
| Field | Is Mandatory? | Description | 
| :---- | :------------ | :---------- |
| entityModificationType | Yes | Type of the modification. Valid values are ADD, REMOVE & CHURN. |
| modificationFrequencyMinutes | Yes | Number of minutes after which to repeat the operation. |
| modificationQuantity | Yes | Quantity of entities to ADD, REMOVE or CHURN (REMOVE and then ADD). For REMOVE and CHURN type of modifications, this number cannot be higher than the specified count of the entity. |
| startAfterMinutes | No | Instead of starting right away, start after 'N' number of minutes from the time when the data generation process was started. | 
| endAfterMinutes | Yes | Minutes after which to end the modification loop running every modificationFrequencyMinutes. This number is from the start of the data generation process even if the startAfterMinutes is defined. This is mandatory because we generate these entities at the start of the data generation process due to parent-child mapping constraints and we need to calculate the total count of entities needed during the data generation process. | 


***

### Expressions implementation
The attribute expressions and the children distribution expression is implemented [here](https://github.com/cisco-open/test-telemetry-generator/blob/master/src/main/java/io/opentelemetry/contrib/generator/core/jel/methods/EntityModelExpressions.java) while the attribute operations expressions are implemented [here](https://github.com/cisco-open/test-telemetry-generator/blob/master/src/main/java/io/opentelemetry/contrib/generator/core/EntityModelGenerator.java#L260).