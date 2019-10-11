**THIS PAGE IS UNDER CONSTRUCTION**

1. Q. *ARTEMIS observed and notified a new hijack alert. What should I do next?*
   
   A. A sample workflow would be: 1) Verify hijack locally (e.g., by checking whether another team announced something that was not planned in case the origin is legal), 2) Check possible mitigation countermeasures (such as contacting the upstreams of the offending AS for filtering). Request to community: please extend this workflow with your favorite flavor!

2. Q. *How do I enable selective logging of BGP hijacks, based on certain attributes?*
   
   A. Please check out [this wiki page](https://github.com/FORTH-ICS-INSPIRE/artemis/wiki/Community-Annotations), which describes how you can use communities to instruct ARTEMIS to automatically annotated hijack alerts (e.g., based on their criticality), and log only the alerts that you consider of certain importance.

3. Q. *How do I enable selective logging of BGP hijack fields on new alerts?*
   
   A. Please check out [this wiki page](https://github.com/FORTH-ICS-INSPIRE/artemis/wiki/Environment-variables), which provides a sample for the `HIJACK_LOG_FIELDS` variable; this dictates what fields should be present in the logged messages. Note that as an extension of the response to Q (2), you can also tune the previous log filter to filter log messages based on certain values of certain fields (e.g., "log only hijack alerts that are related to this hijack AS"; though not probably an extremely useful option in practice, we believe that it can be of use when more advanced filters are added in the future, e.g., "log only messages hijack alerts that have been observed by at least 100 ARTEMIS monitor peers, etc.").

4. Q. *I see a lot of incoming load on the BGP updates; ARTEMIS is not able to process them at line-rate and the load is constantly accumulating. What should I do?*
   
   A. multiple detectors, auto-clean, ... TBD

5. Q. *I know for a fact that a hijack against one of my prefixes took place, but ARTEMIS did not detect it. What are the potential reasons for this?*
   
   A. public monitor limitations for low-impact events, detector was OFF, ARTEMIS op prefix was hijacked, etc....TBD

6. Q. *I want to connect ARTEMIS frontend to my LDAP server. How can I do that?*
   
   A. See this page...TBD

7. Q. *My database has reached large sizes (million+ of BGP updates) within a very small amount of time (hours/days). What are the potential reasons and countermeasures for that?*
   
   A. auto-clean, tend to alerts, etc. TBD

8. Q. *How can I contribute to the ARTEMIS project?*
   
   A. Software, op advice, etc. TBD

9. Q. *I possess a Kubernetes cluster which I can use for pod deployment. Can I deploy ARTEMIS there, and how?*

   A. Yes! Please consult... TBD

10. Q. *My ARTEMIS instance has run into out-of-memory issues. What are the possible causes for this?*
    
    A. Count prefixes, follow memory allocation guidelines...TBD
11. Q. *How do I upgrade the ARTEMIS software?*

   A. quick blurb about git/docker-compose commands

12. Q. *How do I easily incorporate my changes withing the .env and docker-compose.yaml files after an upgrade overwrites them?*

    A. ???

13. Q.  *I'm getting "Bad gateway" when trying to reach the webpage after a docker-compose up -d.  What happened?*

    A.  Misconfigured docker-compose.yaml?  Maybe check the logs, etc
