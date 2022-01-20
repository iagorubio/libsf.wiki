Before to try it !!!

Right now this is the first stages to put into working order an old beta library made by people both more savvy and more clever than me so bear with me please.

The library is working so far with the following caveats:

* The provided nmap fingerprints are old and must be udated. *(1)*
* The library does really need some traffic to the target as it performs its fingerprinting by capping packets with pcap.
* There are some oddities that shows it's a beta library:
    * The fingerprint database must be on a fixed place. No parameter on ledgermain - it's actually just a sample program - to load another database.
    * The library can hang indefinitelly if there is no traffic at all, as pcap gets stuck on *pcap_next* and the timeout is checked out at the for loop, that's never reached as long as no more packets come from the target. *(2)*

> (1) I have downloaded the new nmap fingerprints but as the format have changed, the import program must be updated as well. It may take a little bit as I am kind of busy.
>
> (2) This is explicitly stated on that loop - libsf_get_response.c:64 -  This one must be the very first fix I guess.


