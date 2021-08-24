1) What is Cloud Computing?
It is a delivery of computing services includng servers, storage, databases, networking, software, analytics and intelligence over the internet managed by a cloud service provider (CSP) to offer faster innovation, flexible resources, and economies of scale. One pays only for the cost of cloud services used instead of spending a lot on infrastructure costs, operational costs, Improve agility and time-to-value (organization can start using enterprise applications in minutes).

2) Types of Cloud computing
1) Public Cloud: Public clouds are owned and operated by a third-party cloud service providers, which deliver their computing resources, like servers and storage, over the Internet. Microsoft Azure is an example of a public cloud. With a public cloud, all hardware, software, and other supporting infrastructure is owned and managed by the cloud provider. 
They may be free or sold on-demand and offer on-demand services like infrastructure as a service (IaaS), platform as a service (PaaS), or software as a service (Saas) to users, allowing customers to pay only per usage for the CPU cycles, storage, or bandwidth they consume.
public clouds can save companies from the expensive costs of having to purchase, manage, and maintain on-premises hardware and application infrastructure the cloud service provider is held responsible for all management and maintenance of the system. Public clouds can also be deployed faster than on-premises infrastructures and with an almost infinitely scalable platform. Cloud service providers use groups of data centers that are partitioned into virtual machines and shared by tenants. Tenants may simply rent the use of those virtual machines, or they may pay for additional cloud-based services such as software applications, application development tools, or storage. Companies often use public cloud services for less-sensitive applications that have unpredictable spikes in usage or for storing data that does not require frequent access.
Public clouds are set up the same way as private clouds. Both use a handful of technologies to virtualize resources into shared pools, add a layer of administrative control over everything, and create automated self-service functions. Together, those technologies create a cloud: private if it’s sourced from systems dedicated to and managed by the people using them, public if you provide it as a shared resource to multiple users.And hybrid cloud is a combination of 2 or more interconnected cloud environments—public or private.

2) Private Cloud
 Private cloud is based on the concept of virtualization. A private cloud uses virtualization technology to combine resources sourced from physical hardware into shared pools. This way, the cloud doesn't have to create environments by virtualizing resources one at a time from a bunch of different physical systems. A scripted IT process can just grab all those resources from a single source—like a data supermarket.
Adding a layer of management software gives administrative control over the infrastructure, platforms, applications, and data that will be used in the cloud by helping cloud admins track and optimize use, oversee integration points, and retain or recover data. When the final automation layer is added to replace or reduce human interaction with repeatable instructions and processes, the self-service component of the cloud is complete and that bundle of technologies is now a private cloud. With private clouds, you're completely responsible for all costs at all times. You staff, manage, and maintain all underlying infrastructure. But private clouds can also be delivered by cloud providers as part of a managed private cloud approach. 
Private cloud benefits 
Private clouds reduce instances of underused capacity. They allow the enterprise to automatically configure and reconfigure resources in any way it wants, since those resources aren’t restricted by their physical installations. 

Private clouds provide additional benefits, such as:

Increased infrastructural capacity to handle large compute and storage demands
On-demand services using self-service user interfaces and policy-based management
Efficient resource allocation based on user needs
Increased visibility into resources across the infrastructure

3) Hybrid Cloud
Hybrid cloud is an IT architecture that incorporates some degree of workload portability, orchestration, and management across 2 or more environments. Depending on whom you ask, those environments may need to include:

At least 1 private cloud and at least 1 public cloud
2 or more private clouds
2 or more public clouds
A bare-metal or virtual environment connected to at least 1 cloud—public or private

Public clouds traditionally ran off-premises, but public cloud providers are now running cloud services on their clients’ on-premise data centers.
Private clouds traditionally ran on-premises, but organizations are now building private clouds on rented, vendor-owned data centers located off-premises.
Private clouds traditionally ran on-premises, but organizations are now building private clouds on rented, vendor-owned data centers located off-premises.

How do hybrid clouds work?
The way public clouds and private clouds work as part of a hybrid cloud are no different than how standalone public clouds or private clouds work:

A local area network (LAN), wide area network (WAN), virtual private network (VPN), and/or application programming interfaces (APIs) connect multiple computers together.
Virtualization, containers, or software-defined storage abstract resources, which can be pooled into data lakes.
Management software allocates those resources into environments where applications can run, which are then provisioned on-demand with help from an authentication service.
Traditional hybrid cloud architecture
Hybrid clouds used to be the result of literally connecting a private cloud envrionment to a public cloud environment using massive, complex iterations of middleware. You could build that private cloud on your own, or you could use prepackaged cloud infrastructure like OpenStack®. You would also need a public cloud, like AWS, GCP, Azure, Alibaba cloud, OpenStack. Finally, you would need to link the public cloud to the private cloud. Moving huge amounts of resources among these environments require powerful middleware, or a preconfigured VPN that many cloud service providers give customers as part of their subscription packages:

Google Cloud offers Dedicated Interconnect.
Amazon Web Services (AWS) offers Direct Connect.
Microsoft Azure offers ExpressRoute.
OpenStack provides the OpenStack Public Cloud Passport.

Modern hybrid cloud architecture
Today’s hybrid clouds are architected differently. Instead of connecting the environments themselves, modern IT teams build hybrid clouds by focusing on the portability of the apps that run in the environments.

Think about it like this: Instead of building a local 2-lane road (fixed middleware instances) to connect 2 interstate highways (a public cloud and a private cloud), you could instead focus on creating an all-purpose vehicle that can drive, fly, and float. Either strategy still gets you from one place to another, but there's a lot less permitting, construction, permanancy, and ecological impact if you focus on a universally capable vehicle.

Modern IT teams build hybrid clouds by focusing on the car—the app. They develop and deploy apps as collections of small, independent, and loosely coupled services. By running the same operating system in every IT environment and managing everything through a unified platform, the app's universality is extended to the environments below it.
In more practical terms, a hybrid cloud can be the result of:

Running Linux® everywhere
Building and deploying cloud-native apps
Managing everything using an orchestration engine like Kubernetes or Red Hat OpenShift®

Using the same operating system abstracts all the hardware requirements, while the orchestration platform abstracts all the app requirements. This creates an interconnected, consistent computing environment where apps can be moved from one environment to another without maintaining a complex map of APIs that breaks every time apps are updated or you change cloud providers.

3) Virtualization
Virtualization is technology that allows you to create multiple simulated environments or dedicated resources from a single, physical hardware system. 
Software called a hypervisor connects directly to that hardware and allows you to split 1 system into separate, distinct, and secure environments known as virtual machines (VMs). These VMs rely on the hypervisor’s ability to separate the machine’s resources from the hardware and distribute them appropriately.
The physical hardware, equipped with a hypervisor, is called the host, while the many VMs that use its resources are guests. These guests treat computing resources—like CPU, memory, and storage—as a pool of resources that can easily be relocated. Operators can control virtual instances of CPU, memory, storage, and other resources, so guests receive the resources they need when they need them.
Virtualization provisions the resources that containers can use. These VMs are environments in which containers can run, but containers aren’t tied to virtual environments.
VMs have finite capabilities because the hypervisors that create them are tied to the finite resources of a physical machine. Containers, on the other hand, share the same operating system kernel and package applications with their runtime environments so the whole thing can be moved, opened, and used across development, testing, and production configurations.
