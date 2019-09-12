## Motivation
The basic idea of the generator is to provide a quick and eaay way to generate builder classes
for data container classes. The benefits are described on the standard use case page.

The project should define the standard settings in the `pom.xml` to establish a standard und use
the annotation settings sparingly. Create a class, call `mvn generate-sources` and use the builder.
That should be the routine.

Since most of my data container classes are scattered all over the code that the selection by package
or folder is impractical. Every data class that should have a builder (or accessors) must be annotated.

Changing settings after generation is delicate. The result should always be valid class files but
You might easily end up in a mass of redundent methods. You might want to create the generated classes
and start over again.

You may change the generated code in almost any way that suits you. You may add methods, change the
implementation or parameter names of generated methods. As long as the signature is not changed, the
generator can identify the generated methods. Deleted methods will be generated with the next run,
you might use the `@Ignore` annotation to prevent generation. 

The generator creates methods, but it deletes nothing. If you delete or change a field, the classes
thet use the field won't compile. The generator does nothing to change this.

The generator may even use existing builder classes. This is not fully tested, it is imperative that
the generator settings match the existing builder.

# Standard Use Case
Is described [[here| Standard Use Case]]