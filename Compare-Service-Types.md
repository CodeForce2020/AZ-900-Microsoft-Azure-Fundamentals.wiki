# [Describe the DIFFERENCES between Infrastructure-as-a-Service (IaaS) | Platform-as-a-Service (PaaS) | and Software-as-a-Service (SaaS)](https://docs.microsoft.com/en-us/learn/modules/fundamental-azure-concepts/categories-of-cloud-services)
--- 

## **IaaS** - Infrastructure-as-a-Service: 
---
This cloud service model is the closest to **managing physical servers**; a cloud provider will keep the hardware up-to-date, but operating system maintenance and network configuration is left to the cloud tenant. 

For example: Azure Virtual Machines are fully operational virtual compute devices running in Microsoft's datacenters. 

IaaS is the most flexible category of cloud services. It aims to give you complete control over the hardware that runs your application. Instead of buying hardware, with IaaS, you rent it.

**Advantages:**
- Rapid deployment of new compute devices.

- Setting up a new virtual machine is considerably faster than procuring, installing, and configuring a physical server.

- **No CapEx**. Users have no upfront costs.

- **Agility**. Applications can be made accessible quickly, and deprovisioned whenever needed.

- **Management**. The shared responsibility model applies; the user manages and maintains the services they have provisioned, and the cloud provider manages and maintains the cloud infrastructure.

- **Consumption-based model**. Organizations pay only for what they use and operate under an OpEx model.

- **Skills**. No deep technical skills are required to deploy, use, and gain the benefits of a public cloud. Organizations can leverage the skills and expertise of the cloud provider to ensure workloads are secure, safe, and highly available.

- **Cloud benefits**. Organizations can leverage the skills and expertise of the cloud provider to ensure workloads are made secure and highly available.

- **Flexibility**. IaaS is the most flexible cloud service as you have control to configure and manage the hardware running your application.

**Disadvantages:**

- **Management**. The shared responsibility model applies; the user manages and maintains the services they have provisioned, and the cloud provider manages and maintains the cloud infrastructure.

---

## **PaaS** - Platform-as-a-Service:
---

This cloud service model is a managed hosting environment, where the cloud provider manages the virtual machines and networking resources, and the cloud tenant deploys their applications into the managed hosting environment. For example: Azure App Services provides a managed hosting environment where developers can upload their web applications, without having to worry about dealing with the physical hardware and software requirements.

PaaS provides the same benefits and considerations as IaaS, but there some additional benefits.

**Advantages:**

- **No CapEx**. Users have no upfront costs.

- **Agility**. PaaS is more agile than IaaS, and users do not need to configure servers for running applications.

- **Consumption-based model**. Users pay only for what they use, and operate on an OpEx model.

- **Skills**. No deep technical skills are required to deploy, use, and gain the benefits of PaaS.

- **Cloud benefits**. Users can leverage the skills and expertise of the cloud provider to ensure their workloads are made secure and highly available.  

- In addition, users can gain access to more cutting-edge development tools and toolsets. They then can apply these tools and toolsets across an application's lifecycle.

- **Productivity**. Users can focus on application development only, as all platform management is handled by the cloud provider. Working with distributed teams as services is easier, as the platform is accessed over the internet and can be made globally available more easily.

**Disadvantages:**

- **Platform limitations**. There may be some limitations to a cloud platform that could affect how an application runs. Any limitations should be taken into consideration when considering which PaaS platform is best suited for a workload.
---

## **SaaS** - Software-as-a-Service:
---

In this cloud service model, the **cloud provider manages all aspects of the application environment** - virtual machines, networking resources, data storage, applications, and so on.
- Cloud tenent only needs to provide their data to the application managed by the cloud provider. For example: Microsoft Office 365 provides a fully working version of Microsoft Office that runs in the cloud; all that you need to do is create your content, and Office 365 takes care of everything else.

SaaS is software that is centrally hosted and managed for the end customer. It is usually based on an architecture where one version of the application is used for all customers, and licensed through a monthly or annual subscription

SaaS provides the same benefits as IaaS, but again there some additional benefits.

**Advantages:**

- **No CapEx**. Users have no upfront costs.

- **Agility**. Users can provide staff with access to the latest software quickly and easily.

- **Pay-as-you-go pricing model**. Users pay for the software they use on a subscription model, typically monthly or yearly, regardless of how much they use the software.

- **Skills**. No deep technical skills are required to deploy, use, and gain the benefits of SaaS.

- **Flexibility**. Users can access the same application data from anywhere.

**Disadvantages:**

- **Software limitations**. There may be some limitations to a software application that might affect how users work. Since you are using as-is software you don't have direct control of features. Any business needs and software limitations should be taken into consideration when considering which SaaS platform is best suited for a workload.
---



![Cloud Service Categories](https://docs.microsoft.com/en-us/learn/azure-fundamentals/fundamental-azure-concepts/media/iaas-paas-saas.png)



---
