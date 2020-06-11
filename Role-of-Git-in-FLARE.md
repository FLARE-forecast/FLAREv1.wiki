# Introduction

A common question we encounter when describing FLARE is, what is the role of Git/GitHub in the system? The purpose of this document is to elaborate on the reasons behind the use of Git in FLARE, how it is used, and advantages and disadvantages compared to other related systems. We hope this will not only help clarify how FLARE leverages Git, but also help others in the community better understand if/where Git is a good choice for their systems.

# What is Git?

[Git is a free and open source distributed version control system](https://git-scm.com/). Git has been widely used by the open-source software development community - it is fast, lightweight, and there are open-source implementations widely available for Git clients and servers. 

Git is primarily used to store plain text files - such as source code - and keep track of every update (version) that is applied to files stored in the system. Git has been designed with a focus on text files because it tracks differences between updates - e.g. an update that is a single line of code inserted into a program's source code can be efficiently stored as just the difference. However, Git is not limited to source code - Git can be used to store other types of text files (e.g. many files used in FLARE are text CSV files), as well as arbitrary files (e.g. NetCDF). The main difference is, when handling non-text files, Git loses the ability to store differences only - each new version stores the whole new file.

Git can be used as a general-purpose cloud storage system to store arbitrary files, and it is particularly effective when handling of text files. 

Git follows a client-server design. The Git server holds all committed version of the data in persistent storage, while the client can be used to download, modify, and upload data to the server. Git [implements smart, reliable protocols](https://git-scm.com/book/en/v2/Git-Internals-Transfer-Protocols) for data transfer between client and server over the network, using URLs to identify the server and [HTTP or SSH as transports](https://git-scm.com/book/en/v2/Git-on-the-Server-The-Protocols). Git implementations do most of the heavy-lifting necessary to ensure reliable transfers between clients and servers - even in the presence of failures.

## What is the difference between Git and GitHub?

Git is an open-source protocol, and many implementations of Git exist. For instance, if you run a Linux server, it can be configured to run an open-source Git server, and if you run a Windows or Mac client, you can install a different implementation of a Git client software to access the server. Git is not proprietary and is not tied to any particular operating system, cloud vendor. 

A flagship Git-based service on the Internet is [GitHub](https://github.com). GitHub is a business, which offers free access to projects (up to a size). It is widely used - not just by the software development community, but by many other projects. It also offers a clean, intuitive Web interface to browse data repositories, and has built a large community of of users. You can think of GitHub as a large-scale, cloud-hosted Git server - perhaps the largest installation of a Git server in the world. Still, it is essentially a large Git server - it is no different fundamentally from a Git server you might run on your own network using open source software.

In summary:

* FLARE relies on the *open Git protocol*
* FLARE *does not require GitHub* to work
* A person deploying FLARE *may elect to use GitHub* as a repository for convenience
* A person deploying FLARE *may elect to use any other open-source Git server* as a repository

## What are open-source implementations of Git available?

Git has several open-source implementations, including [GitLab](https://gitlab.com/gitlab-org/gitlab-ce), [Gitea](https://gitea.io), [Gitbucket](https://github.com/gitbucket/gitbucket)

In particular, GitLab has a Web interface and is deployable using containers, making it a good candidate for use in FLARE as an alternative (or complement to) GitHub.

# Why is Git used in FLARE?

## Git is an open protocol with a robust open-source software ecosystem

## Git implements a reliable transfer mechanism

## Git only transfers differences

## Git supports version control

## Git is familiar to many practitioners in the ecology and forecasting communities

## Git servers can be public or private without changes to FLARE

# How is Git used in FLARE?

# What are the challenges in using Git in FLARE?