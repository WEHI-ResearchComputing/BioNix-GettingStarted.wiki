Drop any frequently asked questions you have to yourself in this wiki, along with their answers! It would be of help to future interns who have the same questions.

**What is a workflow?**

As per the name, it is a flow of stages input is put through to produce a desired output. In BioNix context, we typically work with data analysis workflows where data files are passed through various software tools and dependencies to output a desired file.

**Why do we have to wrap software for BioNix?**

Among its other functions, BioNix is a library which contains commonly used bioinformatics tools. However, this doesn’t include all bioinformatics software. Thus, it is necessary for making new software available in BioNix.

**What is a nix build command?**

It builds the derivations described by the Nix expressions in paths. If the build succeeds, it places a symlink to the result in the current directory. The symlink is called result. If there are multiple Nix expressions, or the Nix expressions evaluate to multiple derivations, multiple sequentially numbered symlinks are created (result, result-2, and so on). 

If no paths are specified, then nix-build will use default.nix in the current directory, if it exists. If an element of paths starts with http:// or https://, it is interpreted as the URL of a tarball that will be downloaded and unpacked to a temporary location. The tarball must include a single top-level directory containing at least a file named default.nix.

**What is a derivation?**

Derivations specify all the inputs and procedures required to produce a given build product. If a build product has prerequisites, its derivation will refer to the derivations corresponding to those prerequisites. Nix expressions specify and manipulate derivations.

**What is paths?**