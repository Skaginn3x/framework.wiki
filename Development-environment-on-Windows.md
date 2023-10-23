Todo move to repo 

# What is this

Creating a developing environment on Windows can be a bit of a hassle, this document should make it easier for any one setting it up. 

This will cover the following 
1. Make Linux environment with window subsystem for Linux.
2. Setting up a compiler to make new applications
3. Use [Cockpit](https://github.com/cockpit-project/cockpit/) to configure new and or current applications of `tfc`
4. Propose methods for developing `HMI` with `flutter`


# 1. Make Linux environment with window subsystem for Linux.

This wiki will use Debian to host the Linux environment, why, good question, it is easy to configure it to be rolling release distribution. Why do we need rolling release, the base of `tfc` uses the newest and greatest of `C++` so it makes the developer experience easier to use an up to date distribution. If you like to use an old distribution, like Ubuntu, you would either need to add `PPA` to fetch a new compiler set or build your own compiler.

Let's get to it.

Follow the instructions on [windows-wsl](https://learn.microsoft.com/en-us/windows/wsl/install) or open powershell and run the following command

Check that version of wsl is compliant for the following steps, minimum required is 0.67.6. Please update you have too old   
```powershell
```


```powershell
wsl --install 
```

Next up, enable [systemd](https://github.com/systemd/systemd/) in our environment:
