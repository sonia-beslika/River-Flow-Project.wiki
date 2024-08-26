GitHub Copilot Chat is VS Code gives you clear steps to fixing any problem, it's amazing as a learning tool: 

Official intro 👉 https://youtu.be/Fi3AJZZregI?si=g5KHaQBqPOiGNHKU 

It's a lifesaver when installations go wrong or you get error messages you don't understand. As a beginner, I would never have been able to fix those problems by myself!

GitHub Copilot helped me navigate my way when things went wrong:

- setting up SSH authentication to link VS Code on my local machine to my GitHub account

- setting up a virtual environment for my project's libraries and packages

Some official documentation to understanding environments: https://code.visualstudio.com/docs/python/environments

p.s and I can't guarantee it'll work for you, but the sequence of git bash commands that worked setting up the environment required for my project on my Windows machine (where *myenv* can be the chosen name for the environment) were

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