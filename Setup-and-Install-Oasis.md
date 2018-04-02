* Register an account with [GitHub](https://github.com/).
* Open the Linux terminal (Ctrl+Alt+t). Make a new directory called 'oasis'. Move to that directory and clone the OASIS core loss modelling framework git repository to that directory. 

`$ mkdir oasis`  
`$ cd ~/oasis/`  
`$ git clone https://github.com/OasisLMF/OasisLMF.git`  

## Setting up a Unix environment variable
It is useful to set a Unix environment variable so that you can quickly move to that folder on the terminal. The following instruction sets up the variable $OASIS for as long as your current session lasts.  

`$ export OASIS=$HOME/oasis/OasisLMF/`  

To make this new environment variable work every time you begin a new session, add the above line of code to the end of your computer's .bashrc file and save.  

`$ gedit ~/.bashrc`  
`# My Additions`  
`export OASIS=$HOME/oasis/OasisLMF/`  

It is good practise to write user-defined environment variables all in capitals. Other useful ideas and instructions can be found [here](https://faculty.washington.edu/rjl/uwhpsc-coursera/git.html).
 