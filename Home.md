Welcome to the Complete PCI/GPU Passthrough Setup for Hades Canyon NUC8i7HVK Owners wiki!

[![2:09:08 Complete PCI/GPU Passthrough Setup for Hades Canyon NUC8i7HVK Owners](http://img.youtube.com/vi/gIE9zBtpJw0/0.jpg)](http://www.youtube.com/watch?v=gIE9zBtpJw0 "2:09:08 Complete PCI/GPU Passthrough Setup for Hades Canyon NUC8i7HVK Owners ")


# Disclaimer:
##### 
This guide is a GUI free guide, console only tutorial. (The reason for that is I got bored of constantly having to boot into GUI mode to use Virt-Manager during initial configurations)
Run things in exact order because later commands might have dependencies with previously executed commands or configurations.
This guide is directed to Linux distributions, specifically the latest (as of March 2019) Fedora 29 Server.
If you are trying to use another distribution perhaps this guide will also help you achieve some of the same goals you have.
Trying another distribution means there may be several command syntax differences, so please check your distribution's documentation if you want to use another distribution.
It is not a simple guide, it is an advance guide, for advanced users but also if you are a beginner as i will do my best to guide you through it, and leave no one behind.
This guide is directed mainly to users of Intel Hades Canyon.
If you use other systems or AMD Ryzen CPU's you may also want to look at NPT patches for best performance ( not covered in this guide )
Please also note that with IOMMU enabled and specially with ACS patch applied, there will be DMA from peer to peer, and this may (or may not) corrupt your data.
So, be safe and always backup your important data first!


