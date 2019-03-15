# Annotation Guide
This is a guide to the many available annotations of Elepy.

# Table of Annotations
* [Field Annotations](#field-annotations)
    * [@Identifier](#@identifier)
    * [@Unique](#@unique)
    * [@Searchable](#@searchable)
    * [@Uneditable](#@uneditable)
    * [@PrettyName](#@prettyname)
* [RestModel Annotations](#restmodel-annotations)
    * @RestModel
    * @Service
    * @Create
    * @Find
    * @Update
    * @Delete
    * @Dao
    * @DaoProvider
    * @IdProvider


# Annotations

## Field Annotations

### @Identifier
This annotation signifies that a field is the identifying field of a RestModel. A RestModel can only have one `@Identifier`. Furthermore, the supported Identifier types are String, Long or Integer. 
If no @Identifier is used, Elepy will look for a field with the name 'id', or annotated with `@JsonProperty("id")`

### @Unique
This annotation signifies that a field is unique. It uses `IntegrityEvaluator` and the `Crud` method `#searchInField(Field, String)` to test the uniqueness of a field.

### @Searchable
This annotation signifies that a field is searchable, and should be considered implemented in the `Crud` interface. When you mark a field as searchable, you say that a field should be able to be queried for.

By default, all @Searchable fields can be queried for by specifying a 'q' query parameter in a GET request.

### @Uneditable
This annotation signifies that a field can only be set once. If you try to update the field, an error should be thrown. This error gets thrown by the `ObjectUpdateEvaluator` and gets shown in the Restful Response.

### @PrettyName
This annotation gives a field a pretty name, `@PrettyName("a nice name")`. Pretty names get shown in error messages and on the CMS.

### @Boolean
This annotation signifies that a field is a boolean. It comes with two optional properties, `trueValue` and `falseValue`. These values describe what true and false mean in the context of your application.

Example usage:
```java
@Boolean(trueValue = "This product can be deleted", falseValue = "This product can't be deleted")
private boolean deletable;
```
### @Number

## RestModel Annotations