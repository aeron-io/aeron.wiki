
This section assumes familiarity with [Aeron Terminology](https://github.com/real-logic/aeron/wiki/Protocol-Specification#wiki-terminology) and
[Media Driver Operation](Media-Driver-Operation).

THe C media driver behaves almost exactly how the Java media driver operates. The threading models are the same, except where noted here. And the architecture
is directly analogous.

## Threading Model

A typical media driver has 3 threads. The conductor thread, or the shared thread is run from the main process thread.

## Configuration

All configuration for the C media driver is done, currently, via environment variables. The variables are directly related to the Java properties
for the Java media driver. The environment variables simply have '_' in the place of ".". For example, setting the environment variable `AERON_TERM_BUFFER_LENGTH` is equivalent
to setting `aeron.term.buffer.length` in the Java media driver.

## Operation

The driver can be started simply by executing `aeronmd`.

    $ aeronmd

The driver can be stopped gracefully via `Control-C` or `SIGINT` just like the Java media driver.

## Embedding the Driver

The C media driver may be embeeded quite easily. An example is the driver main itself, 
[aeronmd.c](https://github.com/real-logic/aeron/blob/master/aeron-driver/src/main/c/aeronmd.c), and the API is documented in 
[aeronmd.h](https://github.com/real-logic/aeron/blob/master/aeron-driver/src/main/c/aeronmd.h).
