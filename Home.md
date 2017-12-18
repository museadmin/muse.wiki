# MUSE - Automation Harness

For the past decade or so I have gained a lot of experience designing bespoke automation harnesses using a variety of technologies. In that time I have used a wide variety of off-the-shelf automation harnesses that were created using many different technologies such as Java and Python. Although many of them do a reasonable job, I haven't come across any single solution that implements all of the features and characteristics I would like to see in an automation harness running on a NIX OS.

Most of them seem to fail in at least one of these areas:

* Usability. Most of these harnesses have a fairly steep learning curve and could use a more intuitive design.
* Documentation. Often distributed over online resources and out of date.
* External dependancies such as JRE
* Security
* Language dependent

Lately I have brought my experience to bear on developing an automation harness that embodies all of the features I have wanted to see implemented in a good command line automation harness.

I call this harness **MUSE**, an acronym which stands for: 

**Managed Unix Shell Execution**

MUSE, although originally written as a proof of concept, is currently being pressed into service as an integration test harness. It tests a data warehousing solution for a multinational organisation. It currently sequences the running of some 2523 tests and tasks across a distributed cluster of servers, (Centos Linux). Provides centralised reporting and error trapping and is integrated with Jenkins to provide scheduled testing around the clock in an Agile development environment.

As the first generation of a production ready MUSE 1.0 comes to fruition, I will be writing extensively about its design, detailing exactly why the design choices were made and documenting how the harness is implemented.

Features:

* Shallow learning curve with a minimal grasp of the features required to get results.
* Built in help and tools.
* Does not require a third party RTE.
* Scheduling of tasks across a distributed cluster of servers.
* Plugin architecture.
* Language agnostic. (So can leverage existing tool sets regardless of language used)
* Error trapping is configurable on a per-plugin basis.
* Centralised reporting and summarisation.
* RAD support.
* Stateful.
* Secure.

To see a demonstration of the power of MUSE in action, follow the linked image below to Youtube:

[![You can see this in action here:](https://github.com/museadmin/muse/blob/master/wiki/muse_suite_intro.png)](http://www.youtube.com/watch?v=8PsOiVUlt60 "Introduction to MUSE")