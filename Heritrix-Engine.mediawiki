The code for the Heritrix Engine used by the Heritrix connector can be found [https://github.com/searchtechnologies/heritrix-connector/tree/master/engine-3.1.1 here]. The code was derived from [https://webarchive.jira.com/wiki/display/Heritrix/Heritrix Heritrix] version 3.1.1.5. In order to support the requirements we had for our crawler, we extended it to handle:
*NTLM Authentication Support
*FORMS Authentication cookie expiration detection using a content regular expression
*XSLT transformation, so XSLT pages can be converted to HTML before they get its links extracted
*Password decryption using Aspire
*A ''QueueAssignmentPolicy'' based on curi to allow parallel queues
*Fixed a bug when processing URLs with Whitestapces in javascript Extractor
*Added preferNonDnsResolves to FetchDNS to increase performance for host name resolution

===Building The Heritrix Engine===
Once you've got the code from [https://github.com/searchtechnologies/heritrix-connector/tree/master/engine-3.1.1 here], it's simple a matter of using [https://maven.apache.org/ Maven] to build the code and install it in your repository. You can find the documentation for Maven [https://maven.apache.org/ here], but basically it's just a case of running the Maven command:

  mvn clean install

Once this is built, that's it for the engine.

'''NOTE''': This is a fairly old version of Heritrix, and Heritrix used to say they didn't support Windows. This code will build and pass the unit tests under Windows (we fixed that), but only using Java 6. If you use Java 7, the order of HashMaps changed, and some of the tests fail. I can see no reason why you shouldn't use Java 7, but as I say, the tests would need correction.
