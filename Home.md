Integrating applications is one of the key ingredients for success. SAP is one of the most powerful applications in the world. There are various [tools and methods to integrate SAP with third party applications](https://veonconsulting.com/sap-integration-best-practices/) .

## SAP Third party Integration - Understanding what method works best for you 
Every integration protocol has certain advantages and limitations. Thus One way of integrating may be superior than the other in specific situation. Hence it requires detailed analysis and understanding of the following aspect before deciding on [what protocol and framework work best in a particular situation.](https://www.redhat.com/en/topics/api/what-are-application-programming-interfaces) An integration partner who has worked on multiple protocol should be the preferred choice.

### Security Considerations 
Where is the third party application, supposed to be integrated with SAP, hosted. Some of them may be in-house while rest may be outside the enterprise boundaries. For instance, SAP might be required to integrated with a SaaS based solution, for instance Salesforce. For the two cases above, security becomes crucial in the latter case. 

### Real time versus batch integration
The question to ask here is does the data which need to be exchanged real time or would batch integration be sufficient? An example for the former case is fetching prices or availability of a product from SAP. As far as latter is concerned, an example could be sending entire day [SAP shipment information to shipping company so that they can print the labels.](https://help.sap.com/viewer/072e1e902dfa4546970c7966a47c42da/6.18.11/en-US) 
As you can imagine, too many real time calls can slow down SAP and must be optimally used. 

### Standard out of the box integration functionality
SAP provides many functionality out of the box. Hence instead of embarking an entirely custom development, it is good to analyze what it has provided as standard and if required, build on that. This of course depends on what version of SAP you have. This is discussed next. 

### SAP Version 
The following picture shows the various SAP versions in the market. 
![SAP versions in the market](https://www.veonconsulting.com/wp-content/uploads/2019/05/Various-SAP-Versions-in-market.jpg)
It is one of the basic steps to understand which SAP version you are working on. This not only helps you evaluation your SAP integration options, but also enables you to understand what it has provided by default.  

### Data sensitivity 
Another important aspect to consider is the nature of data which is being shared. Sometimes this could be sensitive information like Personnel information or Credit card details. Extra layer of encryption may be needed during data exchange. 
