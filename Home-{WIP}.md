Welcome to the nsl-infra wiki!

## Items TODO

***
### Imperative to be PRODUCTION ready:
***
1. Application and server logs go to Cloudwatch and finally freeze in S3 ( glacier). 
    1. Ability to monitor logs and raise alarms based on interesting pattern matching. Make the list of patterns plugable.
    1. Install Prometheus/Grafana (or Nagios or similar) at least for consuming JVM JMX matrices ( _and potentially custom JMX beans in future_) 
2. Move Database to RDS. (https://github.com/ess-acppo/nsl-infra/issues/8)
    1. Application layer ( tomcat) becomes stateless ( with exception of local users in LDAP)
    1. Take a daily backup of RDS.
    1. Deploy the app layer instance in a 2nd AZ for high availability. ( lower priority)
3. Login / User management 
    1. Connect to DAWR AD (contact Tham and Glen Hart)
    2. Set up Roles in Jenkins
    3. Set up IAM roles and policies ( if needed) in AWS
    4. _For Application authentication user base is maintained locally. This is to be enhanced by ANBG_
4. Policy around Linux patching.
4. Automation testing  ( imperative for achieving CI/CD) 
5. Jenkins backup (high priority) and improve jenkins installation (master - slave) ( low priority). Set up LDAP integration with DAWR LDAP for user authentication.
5. Switch off http. _Enhance mapper to accept “protocol” in mapper.host table._ If not possible to modify code look at nginx / apache 

***
### Good to have:
***

6. New VPC : ( needs to be incorporated into Ansible scripts)
    1. VPC peering with Jenkins VPC
    2. Accept that
    3. Edit route table to include IGW and VPC peering for Jenkins
    4. Enable public DNS names
7. ASG to monitor applications instead of tomcat manager app.
8. update Ansible script with ASG schedule
9. update Ansible  script with Route 53 
10. aws-infra/tasks/make.yml has bastion host creation commented out as that was not completing but was creating the host. Investigate that. The sg for bastion host has been hard coded until this is fixed.
12. apaches/main.yml: at times create.ldif doesn’t complete successfully leading to logins failing. 
13. Expose unit and integration test html files onto Jenkins console
14. print ELB, DNS name in output of create infrastructure jennies job.
16. Code review step (sonar , gerrit)
16. Connect GitHub repo with Travis CI ( low priority)
17. Purchase reserved instances to reduce cost