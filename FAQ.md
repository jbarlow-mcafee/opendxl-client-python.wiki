# General FAQ

* [I am having trouble running the samples, what can I do to debug them?](#debugsamples)

# General

**Q:** <a name="debugsamples">I am having trouble running the samples, what can I do to debug them?</a>

>**A:** The following steps are generally useful for debugging the client library/samples:
>  * Ensure the [prerequisites for the OpenDXL Python Client](https://github.com/opendxl/opendxl-client-python/wiki/Prerequisites) have been met.
>  * Switch from `ERROR` to `DEBUG` logging in the samples as shown below:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.ERROR)
>     ```
>     
>     Change to:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.DEBUG)
>     ```
