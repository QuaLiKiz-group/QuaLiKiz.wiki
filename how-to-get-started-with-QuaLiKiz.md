You will find below an updated documentation about:

[[Downloading QuaLiKiz|how to get started with QuaLiKiz/downloading qualikiz]]

**Compiling QuaLiKiz**

**Interfacing QuaLiKiz stand alone for JETTO run** 

**Commit a change to the GIT repository**

***
# Downloading QuaLiKiz

1.	You need to be recognized on the GitHub where QuaLiKiz is and ask for a GitHub account here (July 2017): https://github.com/QuaLiKiz-group/QuaLiKiz or by contacting Jonathan Citrin j.citrin@differ.nl, Karel Van den Plassche k.l.vandeplassche@differ.nl or Clarisse Bourdelle Clarisse.bourdelle@cea.fr 

2.	Then to obtain QuaLiKiz, from your home directory on the JACs or Freia: git clone https://github.com/Karel-van-de-Plassche/QuaLiKiz.git yourdir
yourdir is any directory name of your choice (QuaLiKiz is a good choice for “yourdir”!)
You will be asked for your username and password as used to connect on QuaLiKiz GitHub.

To make life easier (no username password verification needed for access), you can upload a public SSH onto your GitHub account, from Freia/JAC. Make a key with "ssh-keygen", type enter enter enter until it's finished. Then, copy the text written in .ssh/id_rsa.pub into "settings”, found when right clicking on your profile on the top right corner of your GitHub screen then “SSH keys". This key should look like:
ssh-rsa areallyveryverylongstringwithlotsoflettersandnumbersandsymbols== username@jac... When you copy paste, make sure that the really long string doesn't contain any newlines as a byproduct from the copy-paste. Then:
git clone git@github.com:Karel-van-de-Plassche/QuaLiKiz.git yourdir

If you've already checked that one out before, just do "git update" there.

3.	Then type:
Cd yourdir
git checkout CEA-QuaLiKiz to obtain the same version as currently employed in JETTO.

**Compiling QuaLiKiz**

Compiling QuaLiKiz in the JAC envt
Log on Freia machines (required modules for compilation are not available on Jacs).
If in bash, change your shell to csh: $exec /bin/csh
Before compiling, in your .cshrc initialization file, include the command "setenv OMP_NUM_THREADS 2". You also need to have the NAG library loaded, so add "module load nag". Retype csh to reload the shell. Now you can compile:
cd yourdir/src
 
./makejac.sh 

**Interfacing QuaLiKiz stand alone for JETTO run: prepare, send and look at results** 

1. Preparing an input file for QuaLiKiz based on a cataloged JETTO run at a given time:
In yourdir /tools, are stored the matlab tools you need to use to read a chosen JETTO run and prepare QuaLiKiz input files. 
From QuaLiKiz, open matlab, then type

">> newrun"

Chose the name of your new run directory, you will then be automatically put in this new run directory.

">>input_QLK_fromJETTO"

You will be asked to give a name to your batch job which you can leave blank, you will then be asked for the pulse number, the JETTO run user ID, its sequence number. You will be asked to choose the time of the analysis. Finally you will have to choose the radial range you want to cover and the number of radial positions at which you want to calculate the unstable mode spectra and the quasilinear fluxes.
 
A figure displaying the main key parameters for the linear stability allows you to check that the parameters you have been reading are the ones you were expecting. 

2. Sending a QuaLiKiz stand-alone run

You are now ready to send QuaLiKiz calculation on your data. To do so from your run directory on the JACs, type: 
mpiexec -np 8 QuaLiKiz.exe (e.g. with 8 cores here, you can also choose 16 cores).
For 25 radial points, 8 wave numbers on 8 processors it will take approximatively 15 sec. 

3. Plotting QuaLiKiz’ s results 
From matlab:

">>plot_QLK_output"

Here are the plotted QuaLiKiz results, for the pulse 92436, userid gszepesi, sequence number 1056, at 51 s.:

A summary of the main input data:

![](https://github.com/QuaLiKiz-group/QuaLiKiz-documents/blob/master/wiki/images/summary_main_input.png)

The most unstable growth rate vs wave number and x:

![](https://github.com/QuaLiKiz-group/QuaLiKiz-documents/blob/master/wiki/images/most_unstable_growth.png)

The spectra at a given normalized radius:

![](https://github.com/QuaLiKiz-group/QuaLiKiz-documents/blob/master/wiki/images/spectra_normalized_radius.png)

The energy fluxes:

![](https://github.com/QuaLiKiz-group/QuaLiKiz-documents/blob/master/wiki/images/energy_flux.png)

A check of ambipolarity calculated using the fluxes or using the D and V decomposition:

![](https://github.com/QuaLiKiz-group/QuaLiKiz-documents/blob/master/wiki/images/D_V_flux_decomposition.png)

The particle fluxes, with the various contributions to the convective velocity:

![](https://github.com/QuaLiKiz-group/QuaLiKiz-documents/blob/master/wiki/images/el_particle_flux.png)
![](https://github.com/QuaLiKiz-group/QuaLiKiz-documents/blob/master/wiki/images/ion_particle_flux.png)
![](https://github.com/QuaLiKiz-group/QuaLiKiz-documents/blob/master/wiki/images/ion2_particle_flux.png)

   
**To commit a change or a new programme to the GIT repository**
git add nameofprog

git commit -m "your comments”

git push origin CEA-QuaLiKiz

git branch (to know on which branch your are)

