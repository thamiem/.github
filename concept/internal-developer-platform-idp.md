## Problem statement
We are addressing a prevalent challenge faced by developers across all IT organizations: the frustrating scenario where a project runs smoothly on a developer's local machine but fails to function correctly in production or other deployment environments. This discrepancy often arises due to variations in configurations, dependencies, or environmental factors, leading to significant disruptions in the development process and affecting overall productivity.


## Proposed solution
The proposed solution involves creating a custom, localized **Internal Developer Platform (IDP)** that will serve as a centralized environment for our developers. This platform will provide a uniform set of VMs and container images, ensuring that developers have access to consistent and reliable resources for running their workloads. By standardizing these platforms, we aim to streamline the software development process, reduce discrepancies in development environments, and enhance collaboration among teams. Additionally, this IDP will facilitate smoother integration and deployment, ultimately accelerating the overall development lifecycle while maintaining quality and stability in the software we produce.


## Tools usage
- Windows, Mac, or Linux host
- Microsoft Visual Studio Code
- Claude Code
- GitHub Copilot
- VirtualBox or VMware Fusion
- Vagrant
- VMs (Ubuntu Linux, Alma Linux)
- Git
- GitHub
- Docker engine
- Docker Hub (Container registry)
- Containerd
- Kubernetes client
- Helm
- Projects code


## Architecture diagram
![[idp-architecture.png|900]]  
![](/asset/image/idp/idp-architecture.png)


## How the IDP works?
**TO DO**


## Business return
Rather than relying on AWS / Azure / GCP cloud-based developer VMs for our development environments, we can take advantage of fully open-source tools, hypervisors, and container technologies to set up and run everything locally on our own hardware. This approach not only provides us with greater control and customization over our development setup but also has the potential to significantly **reduce operational costs** for the organization. By utilizing these open-source solutions, we can **eliminate subscription fees** associated with cloud services and optimize resource usage, leading to substantial long-term savings. Additionally, running a local environment allows for faster development cycles and easier debugging since developers can access and modify the environment directly without the latency that might come from cloud-based systems.