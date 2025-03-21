Welcome to the bios_534 wiki!

# Anaconda and Jupyter

Anaconda and Miniconda are essential tools in data science because they simplify package management and environment handling. They provide a pre-configured ecosystem with key libraries like NumPy, pandas, and scikit-learn, ensuring compatibility and reducing dependency conflicts. Conda environments allow users to isolate projects, preventing version clashes between libraries. 

Anaconda offers a full suite with a user-friendly interface, while Miniconda provides a lightweight alternative for those who prefer a minimal setup. Both make it easy to install and manage Python and R packages, making them invaluable for data scientists working across multiple projects.

## Differences Between Anaconda and Miniconda

The main difference between Anaconda and Miniconda is their size and included packages:

Anaconda is a full-fledged distribution that comes with Python, Conda, and over 250 pre-installed data science libraries like NumPy, pandas, scikit-learn, and Jupyter Notebook. It’s great for users who want an out-of-the-box setup but takes up more disk space.

Miniconda is a minimal version of Anaconda that includes only Conda and Python, allowing users to install only the packages they need. It’s lightweight and ideal for those who want more control over their environment.
Both use Conda for package and environment management, but Miniconda provides a leaner, more customizable setup.

## Installing MiniConda

Miniconda is available for Windows, OSX and Linux although most of you will be using the first two. Proceed to [this link](https://www.anaconda.com/download/success) and select the Miniconda installer appropriate for your computer. If you are installing on a recent Apple make sure to select the "Silicon" installers which correspond to the M series of chips.

<img width="657" alt="screenshot_859" src="https://github.com/user-attachments/assets/acd433bb-9a22-4b9f-9eb4-9a4bfd6255a4" />

## MS Windows Considerations

Microsoft Windows is not the ideal platform for Data Science and Computation although it is the most prevalent type of desktop and laptop available. Conda will still work on Windows systems. 

### Starting the conda Shell

One must use the "Anaconda Shell" to create environments. Once you've installed miniconda go to your "Windows Search Bar" and type the word "Anaconda". You will see something like the following:

<center><img width="332" alt="image" src="https://github.com/user-attachments/assets/7d1a61a6-36cd-4aef-83a4-042cd7b56902" /></center>

You can open the **Anaconda Power Shell**. If you are successful, then you will see the Anaconda Power Shell prompt open as indicated in the picture below. My home folder, for example, is **C:\Users\wsp**. Once you start the Anaconda PowerShell you can enter commands to create the conda environment that we discussed in class. 

<img width="183" alt="image" src="https://github.com/user-attachments/assets/de8921e1-9901-4918-8f9e-ce603d4c684f" />

### Accessing the Class Notebooks

#### 1) Download The Notebooks

You can use your browser to [download the class repository](https://github.com/steviep42/bios_534). It will likely put it into your Downloads folder which in my case is C:\Users\wsp\Downloads Here is a picture of a Windows desktop. Note you should be able to navigate folders in Windows so this part should not be hard. 

<img width="262" alt="image" src="https://github.com/user-attachments/assets/bc107944-14a0-4bfd-b47a-532328a31342" />

#### 2) Put the Downloaded files into your Documents folder

So once you download the file drag it into your Documents folder

<img width="468" alt="image" src="https://github.com/user-attachments/assets/6a7b5450-949d-408f-ae23-0bf7f5506316" />

#### 3) Verify that bios_534-main.zip is in Documents Folder

In your Anaconda Power Shell do the following to verify that bios_534-main.zip is in your Documents folder.

<img width="444" alt="image" src="https://github.com/user-attachments/assets/aecf8990-4aad-4ce1-8ed7-4a440d0b4a29" />

#### 4) Now unzip the bios_534-main.zip file by doing the following:

<img width="468" alt="image" src="https://github.com/user-attachments/assets/1b58f127-4fd8-4a84-8980-328fda2a5180" />

#### 5) Now you can “cd” into the bios_534-main folder.

<img width="402" alt="image" src="https://github.com/user-attachments/assets/2edc3c1d-87c0-4e3a-bdc1-6464fe8bd9ad" />

#### 6) Create and Activate the BIOS 534 Environment

Type the following within your shell prompt. Note scroll to the right to see the entire line.
After executing the following line, “y” to the question of whether you wish to install the files.

```
conda create -n bios534 -c pytorch -c conda-forge python=3.11 scikit-learn jupyterlab pandoc nbconvert pytorch
conda activate bios534

```

<img width="442" alt="image" src="https://github.com/user-attachments/assets/11c3ea2a-29a4-46a3-b548-06bfddcd32da" />

7) Start jupyterlab 

<img width="442" alt="image" src="https://github.com/user-attachments/assets/81b72cf7-0093-4820-8f6a-a051f646a173" />

You will see lots of messages in your PowerShell and a new browser tab. You can double-click the “bios_534-main” folder to enter the repository in the JupyterLab navigator

<img width="468" alt="image" src="https://github.com/user-attachments/assets/f321f5cb-f79a-46b0-bce2-7b0b449e7066" />

8) Then open the “CH_0_DF.ipynb” notebook

<img width="468" alt="image" src="https://github.com/user-attachments/assets/bd55d42f-9d66-41e2-aa3c-637e8cbb3acf" />


## Apple OSX Considerations

Miniconda is available for Windows, OSX and Linux although most of you will be using the first two. Proceed to [this link](https://www.anaconda.com/download/success) and select the Miniconda installer appropriate for your computer. If you are installing on a recent Apple make sure to select the "Silicon" installers which correspond to the M series of chips.

<img width="657" alt="screenshot_859" src="https://github.com/user-attachments/assets/acd433bb-9a22-4b9f-9eb4-9a4bfd6255a4" />

### Starting The conda shell 

After the installation has completed, the best way to access the **conda shell** is to launch the Terminal application which can usually be found on the Dock of your Mac. In the picture below the Terminal icon is surrounded by the red rectangle.

<img width="919" alt="screenshot_860" src="https://github.com/user-attachments/assets/e63cf13e-d405-40ae-83c8-306f96a52ed6" />

If you cannot find it on your Application Dock then you can use the search icon to find "Terminal". Once you have found it then you can launch it. Here is an example. Notice how the default conda environment is called **base**. The default folder is **/Users/tico** Note that your home folder might look different. 

<img width="571" alt="screenshot_864" src="https://github.com/user-attachments/assets/589547ea-23e1-4985-b46d-ce249392df51" />


### Accessing The Course Notebooks

Most modern Apple systems have the **git** application already installed which simplifies the process of obtaining and maintaining the course notebooks and, more generally, any github repository. 

#### 1)  Create a sub folder 

To use this capability to get the course notebooks please do the following in your terminal. Enter the following commands. Again, note that my prompts might be different than yours.

This process will make a folder called "BIOS534.DIR". In reality, this can be whatever name you would like. Pick one that makes sense to you. This is just a guide. 


```
(base) tico ~ % mkdir BIOS534.DIR
(base) tico ~ % cd BIOS534.DIR
(base) tico BIOS534.DIR % pwd
/Users/tico/BIOS534.DIR

```

<img width="633" alt="screenshot_867" src="https://github.com/user-attachments/assets/95969797-e8f4-44da-a5be-208a4b53110f" />

#### 2) Use git to get the repository

Enter the following command in your Terminal Window

```
git clone https://github.com/steviep42/bios_534.git
```

<img width="1043" alt="screenshot_868" src="https://github.com/user-attachments/assets/c1210999-2401-406d-ac79-4eebe5cd05e3" />

#### 3) Create a BIOS 534 conda environment

Type the following commands into your Terminal Window

```
conda create -n bios534 -c pytorch -c conda-forge python=3.11 scikit-learn jupyterlab pandoc nbconvert pytorch
```

you will be asked to answer "y or n" to proceed. Answer "y". You will see lots of messages as packages are being installed. At the end of the installation process you will see something like:

```
Preparing transaction: done                                                                                       
Verifying transaction: done                                                                                       
Executing transaction: done                                                                                       
#                                                                                                                 
# To activate this environment, use                                                                               
#                                                                                                                 
#     $ conda activate bios534                                                                                     
#                                                                                                                 
# To deactivate an active environment, use                                                                        
#                                                                                                                 
#     $ conda deactivate  
```

#### 4) So now activate the newly created conda environment.

Type the following into your Terminal

```
conda activate bios534

```

<img width="826" alt="screenshot_869" src="https://github.com/user-attachments/assets/ea9a9ba7-73e3-4c5e-acac-7f9a8c3df2cf" />

#### 5) Start Jupyterlab

Now you can start Jupyter Lab by typing "jupyter-lab" at the prompt

```
jupyter-lab
```

<img width="912" alt="screenshot_870" src="https://github.com/user-attachments/assets/81676b76-535c-4c7f-ba46-f2fd49736569" />


You will see many messages and eventually a new web browser tab will appear with contents like the following. Note you might be offered the opportunity to select a kernel. If so select the default "Python 3" by hitting the **Select** button.



<img width="1106" alt="screenshot_871" src="https://github.com/user-attachments/assets/8ca28de0-a542-43c1-9d30-3c8a37518d7b" />

Once you have selected the Kernel you will see a screen such as the following. In the navigator window you will be able to see the **bios_534** folder which you should double click to enter after which you can see the course notebooks.

<img width="1106" alt="screenshot_872" src="https://github.com/user-attachments/assets/b629e1af-a96a-4eb1-a763-46c6107534ab" />

The next screen you will see will show all the course notebooks. You can double-click the **CH_0_DF.ipynb** notebook name.

<img width="1081" alt="screenshot_873" src="https://github.com/user-attachments/assets/12526858-f59e-4c46-9d2a-17d6d316741e" />

You will now see something like this:

<img width="1113" alt="screenshot_874" src="https://github.com/user-attachments/assets/dcfc1f1b-51a6-4c21-a7ca-a65ba97abccd" />

## Creating a PDF From a Notebook

To do this is conceptually quite easy as all you will need to do is use the Jupyter Lab interface to do. Note that for all this to work you will 

1) need to install a version of TeX for your system. For Windows go [here](https://miktex.org/download) and select the Windows installer. For an OSX version of Tex go [here](https://tug.org/mactex/mactex-download.html)  

2) Make sure that your BIOS534 conda environment has both the **pandoc** and **nbconvert** packages. If you followed the instructions above to create your BIOS 534 environment then you have these packages installed already. 

3) If you need to install **nbconvert** and **pandoc** into your environment then do the following once you have activated your bios534 environment

```
(bios534) $ conda install pandoc nbconvert
```

### Creating the PDF

The procedure to save a notebook to PDF looks like the following. Let's say you want to save the bios_534_template.ipynb notebook to a PDF. 

1) **File** menu item and then select 
2) **Save and Export Notebook As** and then select
3) PDF


<img width="1077" alt="screenshot_877" src="https://github.com/user-attachments/assets/da964848-f7b0-4fcf-93ad-e83cf32a0880" />

This will create a PDF version of your notebook that you can store locally. 


<img width="1048" alt="screenshot_878" src="https://github.com/user-attachments/assets/93f2f5ab-c848-4d41-8d8d-c831441d6f4c" />

### Create The PDF on Apple Using The Terminal

It appears that some students have experienced issues on Apple OSX when trying the above method when creating the PDF. That is, when following the above procedure they get directed to a page that mentions things like **colorbox.sty missing** or perhaps others files. 

We think this problem is related to students having both MacTex installed alongside TinyTex which many people install as part of the work with R and RStudio. Rather than ask you to remove TinyTex we have found the following work around:

- Make sure MakTex is installed as indicated above
- Open a Terminal Window on your Apple laptop
- Navigate to the folder that contains your homework notebook (e.g. "/Users/myname/Homework")
- Verify that your homework notebook file is present (e.g. BIOS_534_Homework_2_Your_Name.ipynb)
- Make sure your bios_534 conda environment has been activated
- Execute the following commands

```
(bios534) $ ls -l /usr/local/texlive
drwxr-xr-x  20 root  wheel  640 Mar 12  2024 2024
...
...
```

Yours might have "2025" or "2024". Whatever the case make note of the number. Now use
that number in the following commands you will enter in your terminal. On my system the relevant folder is "/usr/local/texlive/2025". It's possible that on your system it could be "/usr/local/texlive/2024"

```
(bios534) $ export TEXINPUTS="/usr/local/texlive/2025//:"
```

So now the following commands will allow you to generate a ".tex" file which can then be used to create a PDF file. Make sure you have activated your bios534 environment.

```
# Note there is are two dashes "--" in front of the "to" argument

(bios534) $ jupyter nbconvert --to latex BIOS_534_Homework_2_Your_Name.ipynb
```

You will then see output such as:

```
[NbConvertApp] Converting notebook BIOS_534_Homework_2_Your_Name.ipynb to latex
[NbConvertApp] Writing 20571 bytes to BIOS_534_Homework_2_Your_Name.tex
```

Then convert the latex file to a PDF file

```
# Note there is a single dash "-" in front of the "interaction" argument

(bios534) $ pdflatex -interaction=nonstopmode BIOS_534_Homework_2_Your_Name.tex
```

You will see lots of lines like the following

```
This is pdfTeX, Version 3.141592653-2.6-1.40.26 (TeX Live 2024) (preloaded format=pdflatex)
 restricted \write18 enabled.
entering extended mode
(./BIOS_534_Homework_2_Your_Name.tex
LaTeX2e <2023-11-01> patch level 1
L3 programming layer <2024-02-20>
(/usr/local/texlive/2024/texmf-dist/tex/latex/base/article.cls
..
..
Output written on BIOS_534_Homework_2_Your_Name.pdf (1 page, 97770 bytes).
Transcript written on BIOS_534_Homework_2_Your_Name.log.
```

The PDF file will now be in the same folder.

```
(bios_534) $ ls BIOS_534_Homework_2_Your_Name.pdf
BIOS_534_Homework_2_Your_Name.pdf
```
