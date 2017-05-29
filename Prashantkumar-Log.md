On Fridays, please devote at least a half hour to reflect on the work you've done over the previous week. Please use this format:

# Friday 05/26/2017

## 1. Dtrace and Dtruss
Dtruss is the shell script which is wrapped around the Dtrace system call. Dtruss can give us the precise details for tracking the system calls for the executable programs in MacOS in a nice text format. It is "supposedly" better than the Strace in other Unix systems. Please see this link [Strace and Dtrace](https://8thlight.com/blog/colin-jones/2015/11/06/dtrace-even-better-than-strace-for-osx.html)

Now comes the new security feature that MacOs has introduced called "System Integrity Protection" aka "SIP". Read more about [SIP](https://support.apple.com/en-us/HT204899). Essentially what it does is It introduced extra layer of security in system folders such as `/usr,/bin,/sbin etc` in a way that even root programs can not modify the contents. Thus called `rootless` mode.

Now, `Dtruss` is a root mode program. After OS X El Capitan, If we want to trace the system calls we have two options. 
1. Disable SIP (Completely or Partially)
2. Run Dtruss in unprotected directories

Let me go through both of these approaches one by one. I will discuss merits and demerits of both in following sections.

### Disable SIP (Completely or Partially)



---
Date
Log of what you've done during the week (can be a bulleted list or as detailed as you want).

---