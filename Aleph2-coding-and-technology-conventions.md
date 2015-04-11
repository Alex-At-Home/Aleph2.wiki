TODO flesh this out

# Languages

JVM only

Use Java8/Scala (/possibly Clojure)

Use functional constructs where possible (eg beans should be immutable - see below)

Use guice for dependency injection of shared services

# Beans

All database objects should be representing as "pojos" (referred henceforth, not quite accurately, as "beans"):
* default constructor (plus user constructor)
* all fields private
* getters and setters should be in the format `"_<fieldname>()"/"_<fieldname>(T t)"`

In addition:
* immutable (no setters - use data_model.util.ObjectUtils to clone)
* minimize nesting
* fields should be "JSON-izable", eg lists, sets, and linkedhashmaps

Jackson should be used for serialization/deserialization.

# Testing

JUnit and Mockito should be used for testing

In eclipse ecl-emma should be used for code coverage

In github, travis and coveralls (JoCoCo) should be used for continuous integration