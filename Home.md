# **Welcome to BOS**
***
## What is BOS?
BOS (aka. Brian's Operating System) is a simple 32-bit operating system with the aim of being a true and efficient ExoKernel.  
  
DO NOTE: As of posting this most functions are not complete (API is missing completely... But will be in the next upload) and likely do not function correctly.  
  
The kernel itself has only three main functions:  
1. Thread Management  
2. Low End Memory Management  
3. Inter Process Communication  
  
The kernel also (will) provides one additional function, API management - which in term is just memory management in the API space.
***
## Why so many versions of BOS?
Well, that is a simple answer, I like to change my mind on a regular basis and have changed design models multiple times. And out of all of the designs 4 were major enough for me to increase version numbers.  
  
Version 0.0.1 was my first (simi-functional) attempt to make a monolithic kernel.  
Version 0.0.2 was my attempt to create a modular kernel.  
Version 0.0.3 was when I introduced my Boot Loader and OSLoader (Fat 12&16) which is not Grub complaint so a (small) rewrite was in order.  
And, version 0.0.4 is my newest attempt - taking all I have learned over the last years and applying it to an ExoKernel design.