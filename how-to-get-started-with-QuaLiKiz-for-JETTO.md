You will find below an updated documentation about:
- [[Downloading and installing QuaLiKiz|how to get started with QuaLiKiz for JETTO#Downloading and installing QuaLiKiz]]
- [[Interfacing QuaLiKiz stand-alone for JETTO run|how to get started with QuaLiKiz for JETTO#Interfacing QuaLiKiz stand-alone for JETTO run]]
- [[Submit changes to QuaLiKiz and tools|how to get started with QuaLiKiz for JETTO#Submit changes to QuaLiKiz and tools]]

***
## Downloading and installing QuaLiKiz
You can find the latest download and installation instruction in the [QuaLiKiz repository](https://github.com/QuaLiKiz-group/QuaLiKiz/blob/master/README.md)

To make life easier (no username password verification needed for access), you can upload your [SSH key to your GitHub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

1. From Freia/JAC. Make a key with "ssh-keygen", type enter enter enter until it's finished. 
2. Copy the text written in .ssh/id_rsa.pub into "settings”, found when right clicking on your profile on the top right corner of your GitHub screen then “SSH keys". This key should look like `ssh-rsa areallyveryverylongstringwithlotsoflettersandnumbersandsymbols== username@jac...` When you copy paste, make sure that the really long string doesn't contain any newlines as a byproduct from the copy-paste.

## Interfacing QuaLiKiz stand-alone for JETTO run
### Preparing an input file for QuaLiKiz based on a cataloged JETTO run at a given time:
In yourdir/QuaLiKiz-matlabtools, you can find the matlab tools you need to use to read a chosen JETTO run and prepare QuaLiKiz input files. 
From the matlabtools folder, open matlab, then type

```
>> run newrun
```

Choose the name of your new run directory, you will then be automatically put in this new run directory.

```
>>input_QLK_fromJETTO
```

You will be asked to give a name to your batch job which you can leave blank, you will then be asked for the pulse number, the JETTO run user ID, its sequence number. You will be asked to choose the time of the analysis. Finally you will have to choose the radial range you want to cover and the number of radial positions at which you want to calculate the unstable mode spectra and the quasilinear fluxes.
 
A figure displaying the main key parameters for the linear stability allows you to check that the parameters you have been reading are the ones you were expecting. 

### Sending a QuaLiKiz stand-alone run

You are now ready to send QuaLiKiz calculation on your data. To do so from your run directory on the JACs, type: 
```
mpiexec -np 8 QuaLiKiz.exe (e.g. with 8 cores here, you can also choose 16 cores).
```

For 25 radial points, 8 wave numbers on 8 processors it will take approximatively 15 sec. 

### Plotting QuaLiKiz’ s results 
From matlab:

```
>>plot_QLK_output
```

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

   
## Submit changes to QuaLiKiz and tools
The standard way to make changes to a GitHub repository that you don't own (like the QuaLiKiz or QuaLiKiz-matlabtools repository), you create a personal repository, and then create a pull request, as described [here](https://help.github.com/articles/fork-a-repo/). If you are a QuaLiKiz developer yourself (you have write access to the repository), you don't need to fork. After you have forked, you can make changes like this:

1. Add your program to your local repository

```
git add nameofprog
```

2. Check the current status (optional, but recommended)

```
git status
```

3. If you're happy with the current status, commit your changes:

```
git commit -m "your comments”
```

4. Upload your changes to the server (your personal forked repository, not to the general one!)

```
git push
```

As soon as you're ready to share your work with the mainline, create a [pull request](https://help.github.com/articles/about-pull-requests/)

