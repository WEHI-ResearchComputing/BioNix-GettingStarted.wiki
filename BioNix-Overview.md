Welcome to the BioNix-GettingStarted wiki!

Since this wiki still a work in progress, it will mainly focus on directing you to other helpful BioNix resources outside of this repository's README.

# 1. What does BioNix do?

## Packages

To understand what BioNix does, we'll briefly explain what packages are since BioNix is heavily involved with them. A software package is a bundle of software, code modules, and dependencies that work together to achieve a common purpose. Some packages revolve around one main application, with all other contents complementing this application. 

Packages also contain metadata; this is information concerning the package such as its name, description, version, a list of dependencies, etc. Such metadata helps users understand the purpose of the package, and how to use them. 

Because of these properties, in bioinformatics, packages are often used as a means to effectively share tools for others to use or build upon (e.g. genomic analysis tools). 

## BioNix

"BioNix is a tool for reproducible bioinformatics that unifies workflow engines, package managers, and containers." Let's break this down:

In bioinformatics, researchers often use workflow engines to automate and organize their data analysis tasks. In this process, many different software packages and libraries are utilized to analyze the data. There are 2 key issues that arise in this operation that BioNix addresses:

**Issue 1**: Data analysis tasks yield different results in different computing environments, resulting in irreproducible outcomes.<br/>
**Goal 1**: To ensure consistent results in different computing environments. b) To make it easy to roll back to different versions of a package

**Issue 2**: Data analysis tasks yield different results when the software and/or their dependencies' versions vary. In addition, installing, updating and managing software packages and dependencies manually may lead to errors (e.g. outdated dependencies)<br/>
**Goal 2**: To make it easy to manage and roll back to different versions of a workflow package.