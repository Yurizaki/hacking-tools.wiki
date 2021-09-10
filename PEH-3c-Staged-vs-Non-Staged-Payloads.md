# Payload
Something we run as an exploit. We send to a victim in order to try and get a shell on the machine.


2 main types:

## Non Staged
* Sends exploit shellcode all at once.
* Larger in size and won't always work.

Example
* windows/meterpreter_reverse_tcp

## Staged
* Sends Payload in stages.
* Can be less stable.

Example
* windows/meterpreter/reverse_tcp

Notice the only difference in the examples is the /
This same naming convention for staged and non-staged payloads.

If one version of the payload doesn't work the other may work.