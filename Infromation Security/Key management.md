# Key management

1. symentric vs asymetric key

key management requirements

1. standard required iso27001 or iso 22301
2. efficient key generation by legit user
3. key distribution
4. efficient storage
5. high secrity on short keys
6. minimum re-keying cost
7. minimum key compromization cost
8. minimum trust on 3rd party
9. efficient key recovery
10. key revoked timly
11. key stored securly and changed regularly

key revocation time

F(t) poision prob that key will be compromized at time t

F(t) = 1+ e^{-mt(1+ p_\delta t)}

m : avg ocuurence of compromize

p: change in power

therefore expiration time = log_e {1/F(t)}

 

threshold = 1/(criticality * noramlized len of key)

 

 

anomaly detection

1. behaviour based : stats
2. protoocl based : holes in protocol based
3. traffic based : more/less tracif based

 

1. intrusion detection

 