If we want the application to scale to many servers, there’s an important requirement for the programming model: it will have to be asynchronous, allowing components to continue working while others haven’t responded yet,

The messages need to be immutable, meaning that they can’t be changed once they’re created. This makes it impossible for two actors to change the same message by mistake, which could result in unexpected behavior.
Immutability is an absolute necessity when it comes to concurrency and is another restriction that makes life simpler, because there are fewer moving parts to manage.

An actor is a lightweight process that has only four core operations: create, send, become, and supervise. All of these operations are asynchronous.