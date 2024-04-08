# Welcome to the Home_Server wiki!

## What this project is about and why am I building this:

As people age, they find it harder to interact with the technology that is flooding their environment, regardless of how seamless the interaction within the items in a single ecosystem is, the setup, maintenance and security around this becomes a daunting task and often ends up making them more vulnerable, not to mention feeling overwhelmed and impactng their overall state of mind.

I am a firm believer that you can use something without having to know how it works behind the scenes, but... This is not true in technology, if you are unaware of how it works, you will be prey for someone that does. And here is where the story of why I need to build this comes into existence.

My mom is almost 90 years old, she is functional and aware of her surroundings and does not need any special assistance for everyday life. Her sons have bought several different gadgets to make her life easier, she uses her tablet every day, she uses her phone and emails/texts and installs and uses apps as any person would.
The problem starts when something (for any reason) does not work as expected. Netflix goes down, for example...
She may try to fix it herself since she does not want to inconvenence us, or she may ask a friend (also in her age group) for advice...
This inevitably makes the problems worse.

Now in this scenario we had no malicious intent. But lately there has been a sharp increase in targetting her age group to scam them in several ways. And it happened.

So what is the answer for this? making things simple for her, and providing her with an AI assistant that she can turn to that is contained within her home, and whose back-end is a larger AI that runs over the secure network I set up to ensure there is a minimum set of security and safety items deployed (Firewall, DNS, Antivirus, Home safety, and some basic biofeedback). This makes it so that she can ask this AI in plain words what she wants it to do, and it will interact with the underlaying equipment for her.

NOTE: if the AI or interaction were to fail, she will need to call, if the larger AI has not been able to restore operations within a logical amount of time.

I want to be able to do this without breaking the bank, and taking away most of the items that become the top 10 reasons something stopped working.

By removing remote controls and using IR blasters, we can eliminate the problem of her needing to fiddle around with the TV remote, the cable box remote and the sound system remote. (You have no idea how many times the issue is having tuned off or destroyed the configuration of the environment by using the wrong remotes, and it has happened to me as well, so I would rather fix this from the start.)

Now there are other items that are a little more difficult. Like updating the laptop, ensuring she does not go to scam sites, reducing the amount of possible risk she is exposed to without eliminating her freedom to do things. A firewall is great, but every so often there is a game or app that complains about ad blockers, or a firewall rule does not allow you to go to a site or do something you legitimately need to. And I cannot expect my mom to know how to fix that, or to have to feel inadequate becasue of things like this. 

So, being the nerd I am, I will start with the automation of the basic setup for the home, and build from there.

This can be expanded and modified to be used in different scenarios, possibly even at enterprise level as I am able to mature the system and the decision making, interaction beyond the basic LLM, etc.

## So WHAT AM I `ACTUALLY` BUILDING?

I want to take a Microservice based approach to build this environment, so it becomes easier later on to upgrade and modify it for different uses.

So, the high level architecture is:

4 sites are interconnected. (all homes)
Each site will host its own set of services that vary depending on the need (for example one home may have an IPTV setup and another may not, one may have Wifi and another may not, etc.. but they will all need a base, core set of services to be deployed: AI, FIREWALL, HOME AUTOMATION)

A central AI will:
         1) Take care of metadata harvesting to define top 10 for each site and dynamically push the appropriate scripts to be locally housed while the local AI purges the least/never used scripts.  
         2) Handle failure requests for the deployment of the core services and re-deploy/fix/patch them as necessary.

All automation is based on an Infrastructure as code base. To automate the build of a Physical/virtual environments by basing myself in Ansible, Terraform, k3s, and others.


## My LAB Environment: Where this is being built and tested

The lab is a series of small separate mini-pcs. I have a mix of Lenovo (2x), Dell (2x) and Protectili (1x) mini PCs that host the virtual machines and containers. i also have a NAS device as well as a Mac M1 used for the AI system. (You can always deploy without the AI or use a Windows machine with an appropriate GPU, I have not tested on Linux with GPU. Not recommended to place it on a Virtual environment unless you can do PCI passthrough of the GPU, as performance is impacted heavily without this.)


                                                                  ┌───────────┐    
                                                          ┌───────┤ Terraform │    
                                                          │       └───────────┘
                                                          │    
                                                          │       ┌───────────┐    
                                        ┌─────────────────┴───┐   │    PXE    │    
                                ┌───────┤   Management SW     ├───┤  ANSIBLE  │    
                                │       └─────────────────────┘   └───────────┘    
                                │                                                  
             ┌──────────┐  ┌────┴─────┐  ┌─────────────────────┐    ┌──────────┐    
             │ISP Router├──┤ Firewall ├──┤      LAB SWITCH     ├────┤ LOCAL AI │    
             └──────────┘  └──────────┘  └──────┬─┬─┬─┬────────┘    └──────────┘    
                                                │ │ │ │                                
                                                │ │ │ │       ┌────────────────┐      
                      ┌───────────┐             │ │ │ └───────┤ Bare Metal K3s │        
                      │           │             │ │ │         └────────────────┘    
                      │    NAS    ├─────────────┘ │ │                                   
                      │           │               │ │         ┌────────────────┐       
                      │           │               │ └─────────┤ Bare Metal K3s │    
                      └───────────┘               │           └────────────────┘   
                                                  │                                   
                                                  │           ┌────────────────┐     
                                                  └───────────┼─Bare Metal K3s │       
                                                              └────────────────┘
