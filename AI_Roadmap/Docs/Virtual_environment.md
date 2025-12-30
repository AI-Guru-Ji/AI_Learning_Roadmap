# How to create virtual environment in python ?

# What is VE?
A virtual environment in Python is an isolated environment where you can install packages and dependencies for a specific project without affecting the global Python installation or other projects. It helps in managing dependencies efficiently, especially when different projects require different versions of the same packages or libraries.

# Why Create a Virtual Environment?
1. Dependency Management: Different projects may need different versions of the same library. Virtual environments allow you to install the necessary versions without conflicting with each other.
2. Isolation: It isolates the project's dependencies from the system-wide packages, ensuring that installing/upgrading a package for one project doesn’t interfere with another project.
3. Consistency: Virtual environments help maintain consistent environments across different machines (local, staging, production), ensuring reproducibility.
4. Avoid Global Installation: When working on multiple projects, managing all dependencies globally can become cumbersome and prone to version conflicts.


# Types of Virtual Environments in Python

1. venv: Lightweight, included in Python 3.x.
python3 -m venv myenv
# Linux/Mac
source myenv/bin/activate

2. conda: Best for data science, supports multiple languages and dependencies. Conda is a package manager that manages virtual environments for Python as well as other languages. It comes with the Anaconda or Miniconda distribution.

conda create -p myenv python==3.8

To activate this environment, use
$ conda activate /home/shivam/Downloads/Road/Practice/myenv

To deactivate an active environment, use
$ conda deactivate

3. virtualenv: More flexible, supports both Python 2.x and 3.x.

4. pipenv: Combines pip and virtualenv into one, good for Python projects.
