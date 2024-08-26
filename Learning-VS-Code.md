Setting yourself up in an Integrated Developer Environment (IDE) editor will make your life a million times easier. 

I chose VS Code and I'm really happy with it. This is the official guide to installation: https://youtu.be/B-s71n0dHUk?si=PFnmiCpnWgVEvevs.

This YouTube video got me using Jupyter Notebooks in VS Code: https://youtu.be/h1sAzPojKMg?si=HcATBL4NjEvbjJpc

And this YouTube video got me using VS Code as my LaTeX editor: https://youtu.be/4lyHIQl4VM8?si=9oiSAtP8cZ3igPf2

If you're quite partial to a book, this one is recent and available through the OU Library: Del Sole, A. (2023) *Visual Studio Code Distilled: Evolved Code Editing for Windows, MacOS, and Linux*, 3rd Edition https://library-search.open.ac.uk/permalink/44OPN_INST/kcmm4g/cdi_askewsholts_vlebooks_9781484294840

GitHub Copilot Chat is VS Code gives you clear steps to fixing any problem, it's amazing as a learning tool: https://youtu.be/Fi3AJZZregI?si=g5KHaQBqPOiGNHKU 

It's a lifesaver when installations go wrong or you get error messages you don't understand. As a beginner, I would never have been able to fix those problems by myself!

GitHub Copilot helped me navigate my way when things went wrong:

- Setting up SSH authentication to link VS Code on my local machine to my GitHub account

- Setting up a virtual environment for my project's libraries and packages

Some official documentation to understanding environments: https://code.visualstudio.com/docs/python/environments

p.s and I can't guarantee it'll work for you, but the sequence of git bash commands that worked setting up the environment required for my project on my Windows machine (where *myenv* can be the chosen name for your environment) were

```
pip install virtualenv

virtualenv myenv

python -m venv myenv

source myenv/Scripts/activate

pip install numpy pandas matplotlib seaborn ipykernel

python -m ipykernel install --user --name myenv -display-name "Python (myenv)"

```
at which point, if all has gone well, you can restart VS Code and select 'Python (*myenv*)' from the list of available kernels for your Jupyter NoteBook to work.

If not, GitHub Copilot will tell you what to do next 🙂 



 

