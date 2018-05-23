# Questions

1. [Why am I getting a "Permission denied" error when trying to clone the GitHub repository?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#1-why-am-i-getting-a-permission-denied-error-when-trying-to-clone-the-github-repository)

2. [How can I rename the binary files for the required dependencies?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#2-how-can-i-rename-the-binary-files-for-the-required-dependencies)

3. [Why am I getting this PaPaRa error: "Enable multithreading to use std::thread: Operation not permitted"?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions/_edit#3-why-am-i-getting-this-papara-error-enable-multithreading-to-use-stdthread-operation-not-permitted)

# Answers

### 1. Why am I getting a "Permission denied" error when trying to clone the GitHub repository?

This is the example error output referred to:
```
Warning: Permanently added the RSA host key for IP address 'XXX.XXX.XXX.XXX' to the list of known hosts.
Permission denied (publickey).
fatal: Could not read from remote repository.
```

This error is likely due to issues with your ssh configuration. Fortunately GitHub repos can also be closed with HTTPS. So instead of this command:
```
git clone git@github.com:picrust/picrust2.git
```

Try this:
```
git clone https://github.com/picrust/picrust2.git
```

### 2. How can I rename the binary files for the required dependencies?

If you downloaded the static binary ```papar_static_x86_64``` (for example) you will need to rename this to be ```papara```.

One way to do this is to make a symbolic link to the original file.

```
ln -s /path/to/papar_static_x86_64 /path/to/new/papara
```

Please note that this symbolic link will need to be placed within one of the folders found in your $PATH variable.


### 3. Why am I getting this PaPaRa error: "Enable multithreading to use std::thread: Operation not permitted"?

This error is likely due to an incompatibility between the static PaPaRa binary and your system. If you re-install PaPaRa from the source this issue may be resolved.