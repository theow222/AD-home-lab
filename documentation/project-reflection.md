# Project Reflection

## Looking Back

When I started this project, I knew what Active Directory was, but I didn't have much experience actually setting up and managing a complete Windows domain. I wanted to change that by building a small virtual environment to practice instead of just learning the theory.

I created a fictional company called **Woodley Techn** and built it using two virtual machines in Oracle VirtualBox. One runs Windows Server 2025 as the domain controller, and the other runs Windows 11 Pro as a domain client. I set up the `corp.local` domain and gradually built out the environment with users, security groups, department folders, DNS, DHCP, and Group Policy.

What started as a pretty simple idea turned into a much bigger learning experience than I expected.

---

## Challenges & Troubleshooting

This was definitely the most valuable part of the entire project. Almost every major part of the lab came with something that needed a bit of troubleshooting, and I had to work through the problems before I could just move on.

**1. Getting the virtual machines running**

My Desktop Computer has Windows 11 Home, 16 GB of RAM, and limited free storage. I realized it would be difficult to comfortably run both virtual machines on that setup, so I wanted to move the lab to my school laptop with Windows 11 Pro, 32 GB of RAM, and considerably more storage. This would work well in theory but I wanted to use my desktop's peripherals which lead me to using RDP so I could work on that laptop from my desktop.

Shortly after moving, I ran into VirtualBox problems. The Windows 11 client initially failed to boot properly causing a completely black screen, and I was very confused while attempting to troubleshoot. The issue eventually turned out to be that having exactly two processor cores enabled on that specific version of VirtualBox would cause the machine to be unable to load at all. This lead me to trying one core but I realized quickly that in order to install Windows 11, two processor cores are required. The final switch was to 3 cores and that finally allowed the client to boot normally.

**2. Group Policy and password settings**

One of the more frustrating issues happened while configuring password policies. The login process was not behaving as expected, and I kept running into a password problem. I was using the option "user must change password at next logon" each time I would enter a password I wanted it just kept telling me to enter a new password.

In order to fix this I just simply disabled the option forcing me to change the password at next logon. This frustrated me specifically because I feel like there was a way to get around it without unchecking the option but I wanted to save time troubleshooting.

**3. Department folder permissions**

Setting up the IT, HR, and Sales folders was another area where I had to slow down and pay attention to the details. I used NTFS permissions to make sure each department had access to its own resources while the those with high enough access retained access.

If I get this step wrong It could have real consequences when working with real domains and remembering to test the permissions is almost as important as setting them up in the first place. I made sure I was able to login to Alex and Sarah's Accounts and have access to only their own departments folder.

**4. Getting the network services working together**

DNS and DHCP were important parts of getting the client working properly. I configured the server with a static address, set up DNS for the domain, created a DHCP scope, and configured the options that would be provided to the client.

I then checked the address leases, scope options, and client connectivity to verify the configuration. This helped me understand how a client receives its network settings and why DNS configuration matters in an Active Directory environment.

---

## What Went Well

Despite the issues along the way, I was able to get the main parts of the environment working together.

Some of the things I was especially happy to get working:

- **Active Directory:** Built the domain structure and created users and security groups for different departments.
- **Domain integration:** Successfully joined `CLIENT-01` to `corp.local` and tested domain user logins.
- **Group Policy:** Configured password-related policies and worked through policy settings that were not applying as expected.
- **Access control:** Set up department-specific folder permissions using security groups.
- **DNS and DHCP:** Configured network services and verified that the client received its network configuration.
- **Documentation:** Captured screenshots and documented the setup, configuration, and testing so the project could be understood by someone other than me.

---

## What I Took Away From It

Before this project, I mostly understood these technologies but actually building the lab helped me enforce my knowledge on how they are actually configured and depend on each other .

For example, creating a domain user is only one part of managing a domain. That user needs to authenticate through Active Directory, receive the correct network configuration, resolve domain names through DNS, and have the appropriate permissions to access resources. Seeing all of those pieces working together made the concepts much easier to understand.

I also learned that troubleshooting is a big part of systems administration. A setting can look correct but still cause problems elsewhere, so checking configurations, testing changes, and understanding what went wrong are just as important as setting everything up in the first place.

## What I'd Like to Improve

There are still areas I want to explore further. I'd like to become more comfortable with PowerShell and learn how to automate some of the account and administration tasks I completed manually. I also want to build on this lab with more advanced networking, additional users and computers, and more detailed security policies.

I don't see this as something I've learned everything from. I see it as a starting point that I can keep expanding as I gain more experience.

---

## Final Thoughts

I'm proud of how this project turned out, not just because I got the lab working, but because of everything it took to get there. I started with limited experience, ran into problems I didn't immediately know how to solve, and gradually built an environment that I can now explain, demonstrate, and continue working on.

Having the finished lab, screenshots, and documentation gives me something practical to show for the work I've put in. More importantly, I have a much better understanding of Windows Server, Active Directory, and the role these systems play in managing a business network.

