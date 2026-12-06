# Distributed Systems with Java

**Notes**:

- Shift to Jetbrains IDEs
- Avoid classic/traditional Java. Java changed dramatically in the last decade. Use the modern idioms

# Java Language

### Topics to Cover

- Object Oriented Programming - reference types, classes, inheritance, enum
- Type System - Interfaces, generics
- Error handling - exceptions, try with resources
- Collections, Sequenced Collections, Algorithms
- Functional Programming - Functional interfaces, lambda expressions, Streams
- Data Oriented Programming - records and sealed interfaces(discriminated unions)
- Concurrency - Threads, ForkJoinPool, Locking mechanisms, Atomics, Virtual Threads, Structured Concurrency, Parallelism
- Annotations

### OOP
- Chapters 2, 3, 4, 8 and 9 from [Head First Java](https://www.amazon.com/Head-First-Java-Brain-Friendly-Guide/dp/1491910771). Even if you already know Java, these chapters are must read. This is an excellent introduction to Java and Object oriented programming. Most books are terrible at this topic.
- Chapters 4 and 12 from [The Java Programming Language](https://www.amazon.com/Java-Programming-Language-4th/dp/0321349806)

### Functional Programming

- [Modern Java in Action](https://www.amazon.com/Modern-Java-Action-functional-programming/dp/1617293563)
- [A Functional Approach to Java: Augmenting Object-Oriented Java Code with Functional Principles](www.amazon.com/Functional-Approach-Java-Augmenting-Object-Oriented/dp/1098109929)

### Concurrency

- [Loom in JDK 25: Virtual Threads, Structured Concurrency, and Scoped Values by Remi Forax, José Pa](https://www.youtube.com/watch?v=962JVfxyuTk)
- [Modern Concurrency in Java](https://www.amazon.com/dp/1098165411)

### Best Practices
- [Effective Java](https://www.amazon.com/dp/0134685997)
- [Nulls are dead – Moritz Halbritter | IntelliJ IDEA Tech Talks](https://www.youtube.com/watch?v=tpz-FSs6oO4)
- [Design Patterns](https://www.amazon.com/dp/0201633612)
- [The Well-Grounded Java Developer, Second Edition](https://www.amazon.com/dp/1617298875)


## JVM, Performance, Troubleshooting

### Talks
Each one of these talks is important, though there is some minor overlap.

- [JVM Anatomy 101](https://www.youtube.com/watch?v=BeMi8K0AFAc)
- [Principles of Memory Management in Java](https://www.youtube.com/watch?v=xr73mR7ii9M)
- [Java Memory Leaks by Victor Rentea](https://www.youtube.com/watch?v=-0vkHxlGlOU)
- [Java Memory Management Best Practices](https://www.youtube.com/watch?v=pq2ZO3tQXW8)
- [Garbage Collection in Java - The progress since JDK 8](https://www.youtube.com/watch?v=L68zxvl2LPY)
- [Java's G1 Garbage Collector](https://www.youtube.com/watch?v=2PIBF92iOvQ)
- [ZGC: A Decade of Redefining Java Performance](https://www.youtube.com/watch?v=Of0fvtIRwzY)
- [Java AOT in Production at Netflix](https://www.youtube.com/watch?v=4kEh8hxAP4U)

### References

- [JVM Performance Engineering](https://www.amazon.com/dp/0134659872)
- [Graalvm](https://www.graalvm.org/latest/introduction/)
- [Java Performance](https://www.amazon.com/Java-Performance-Depth-Advice-Programming/dp/1492056111)


## Distributed Services with Spring Boot

Spring Boot is the most popular framework for creating distributed systems applications including microservices in Java. Josh Long is the best teacher on the topic. Start with the following master.dev course. Covers older version of spring technologies. Covers Spring, Spring Data, Spring MVC, Kafka integration, Security, Spring AI. 

- [Enterprise Java with Spring Boot](https://master.dev/courses/spring-boot/)

You could setup spring project in Intellij Idea with this updated video

- [Bootiful IntelliJ IDEA by Josh Long | IntelliJ IDEA Conf 2026](https://www.youtube.com/watch?v=Ijdk06qjtdo)- 
- [Spring Quickstart](https://spring.io/quickstart)

### Essential Talks

#### Spring Security

- [Bootiful Security by Daniel Garnier Moiroux, Josh Long](https://www.youtube.com/watch?v=W-OKVLMtPAw)
- [Spring Security, demystified by Daniel Garnier Moiroux](https://www.youtube.com/watch?v=iJ2muJniikY)
- [Spring Security: The Good Parts by DANIEL GARNIER-MOIROUX](https://www.youtube.com/watch?v=kwxRe-4dnVU)

#### Updated Talks

- [Bootiful Spring Boot 4 by Josh Long @ Spring I/O 2026](https://www.youtube.com/watch?v=6zfuCPQzrwE)
- [Bootiful Security by Daniel Garnier Moiroux, Josh Long](https://www.youtube.com/watch?v=W-OKVLMtPAw)
- [New in Spring Security 7: MFA, OAuth2 and more by Daniel Garnier @ Spring I/O 2026](https://www.youtube.com/watch?v=zO-bktrLju8)
- [Bootiful gRPC by Josh Long & Dave Syer @ Spring I/O 2026](https://www.youtube.com/watch?v=2GHM153fs8g)

### Web

- [Top 10 Rest API Design Pitfalls by Victor Rentea @ Spring I/O 2025](https://www.youtube.com/watch?v=u_5JppAExDs)

#### Observability

- [Demystifying Observability for Spring Applications by Timo Salm / Tiffany Jernigan @ Spring I/O 2026](https://www.youtube.com/watch?v=1LVzd9Wggg0)
- [Micrometer Mastery: Unleash Advanced Observability in your JVM Apps by Tommy Ludwig & Jonatan Ivanov](https://www.youtube.com/watch?v=Qyku6cR6ADY)
- [I Can See Clearly Now: Observability of JVM & Spring Boot 2-3-4 apps @ Spring I/O 2026](https://www.youtube.com/watch?v=CForWeFM8aI)

#### Architecture

- [Hexagonal Architecture in Practice, Live Coding That Will Make Your Applications More Sustainable](https://www.youtube.com/watch?v=3siPsq17NAU)
- [Spring Tips: Spring Modulith](https://www.youtube.com/watch?v=MYEx0kO2-8A)
- [Crafting a self-documenting Modular Monolith with DDD principles (theory not included) @ Spring I/O](https://www.youtube.com/watch?v=O3Cytc-sJSc)
- [From Chaos to Cohesion: Building Modular Monoliths in the Real World by Patrick Baumgartner SIO26](https://www.youtube.com/watch?v=wOKjf9gMWSw)

#### Auth

- [Authorization in Spring Security: permissions, roles and beyond by Daniel Garnier-Moiroux @Spring IO](https://www.youtube.com/watch?v=-x8-s3QnhMQ)

#### Testing, Performance and Debugging

- [Spring Debugger New Power: Where Should I Click to Demystify Spring Boot Magic?](https://www.youtube.com/watch?v=cUofXEeCCXo)
- [Spring Boot testing: Zero to Hero by Daniel Garnier-Moiroux](https://www.youtube.com/watch?v=u5foQULTxHM)
- [Troubleshooting Spring Boot Applications with the Spring Debugger](https://www.youtube.com/watch?v=XWoivKnqsyo)
- [Concurrency in Spring Boot Applications: Making the Right Choice by Andrei Shakirin](https://www.youtube.com/watch?v=vhHDlSV_0zg)
- [Optimizing Cloud Native Java](https://www.amazon.com/Optimizing-Cloud-Native-Java-Application/dp/1098149343)
- [How Netflix Uses Java - 2026 Edition](https://www.youtube.com/watch?v=ucJTPda_zx0)
- [Mastering Testcontainers by Oleg Šelajev](https://www.youtube.com/watch?v=0kXEwo0XFaY)

### References

- [Spring Framework Essentials](https://spring.academy/courses/spring-framework-essentials)
- [Spring Boot](https://spring.academy/courses/spring-boot)
- [Spring in Action](https://www.amazon.com/Spring-Action-Sixth-Craig-Walls/dp/1617297577)

- [A practical approach to Java Memory Model with Andrzej Czarny](https://www.youtube.com/watch?v=pS5dPQwgnYo)
- [Get The Most Out of Virtual Threads in Java 25](https://www.youtube.com/watch?v=4_UpZv21D3k)
