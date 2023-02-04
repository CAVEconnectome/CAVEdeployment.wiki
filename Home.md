Welcome to the CAVEdeployment wiki!

Here we will list some common issues and their solutions.

1. I updated my configuration but the settings don't seem to be taking effect on a service.
Answer: ConfigMaps and secrets do not automatically reload on deployed pods when you update them with the same name.
This is why we have config map version numbers for most services. Increment that number will trigger a redeployment of the associated pods. 
Otherwise you need to retrigger deployment via kubernetes (there are many ways to do this).

2. Users are seeing a JWT error on neuroglancer that is preventing them from working with a service.
Answer: The PCG service likely requires a service account key to access or write to some resource, and that service account key has expired. Look through the service accounts you have added to the PCG service and find the expired one and get an updated key from wherever you were given it. 

