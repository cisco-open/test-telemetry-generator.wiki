The entity/resource model definition YAML is used by test data generator tool to understand and generate all of the entities that are required for the data generation. The YAML file consists of a list of entity definitions and each item in the list defines the type of entity to be generated. A live example is available [here](https://github.com/cisco-open/test-telemetry-generator/blob/master/example-definitions/entity-definition.yaml).

In the definition of each entity the following fields must be provided:
| Field | Description |
| :---- | :---------- |
| name | Type of the entity to be defined. |
| count | The number of entities of this type to be generated. |
| attributes | List of key-value pairs in the format <ATTRIBUTE_NAME, VALUE_EXPRESSION> where each pair defines an attribute to be sent for the specified entity type and an expression for the value that should be evaluated to generate the value for that attribute. See [Attribute Value Expressions]. |

Other than the above mandatory fields, the following fields can also be defined for each entity:
| Field | Description |
| :---- | :---------- |
| childrenDistribution | Used to define a parent-child type relationship between two entity types. You define the relationship on the parent entity as a list of key-value pairs in the format <CHILD_TYPE, DISTRIBUTION_EXPRESSION> where each pair defines a child type and an expression that should be evaluated for each parent entity to obtain the number of child type entities to be mapped as its children. See [Children Distribution Expressions] |
| attributeOperations | List of expressions that should be evaluated to perform certain operations for all entities of the defined type. For example, copying attributes from parent entities. See [Attribute Operation Expressions] |
| runtimeModifications | List of entity ADD, REMOVE or CHURN operations that should be performed when the data generation is in progress. See [Runtime Modifications] |

[### Attribute Value Expressions](#attributes)