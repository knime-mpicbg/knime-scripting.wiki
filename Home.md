==Overview==
[[http://idisk-srv1.mpi-cbg.de/knime/github-wiki/images/Scriptingnodes.png]]

Knime provides powerful and flexible means to mine data. However, as many methods are implemented just for data modeling languages like R or Matlab, it is crucial to integrate these languages into Knime. To some extent this is already possible. However, from our daily work we’ve learned that many users need to use scripts without having any background in scripting. Thus we implemented a new open source scripting integration framework for Knime, which is based on RGG templates [1]. Its main purpose is to hide the script complexity behind a user-friendly graphical interface. Furthermore, our approach goes beyond the existing integration of R as it provides better and more flexible graphics support, flow variable support and an easy-to-extend server-based script template repository. 

[http://www.biomedcentral.com/1471-2105/10/74 1 RGG: A general GUI Framework for R scripts; Ilhami Visne, Bioinformatics, 2009, 10:74 ]

<br>

==Installation==

The latest version the Scripting tools is available from the [http://tech.knime.org/community Knime community repository]. To install them, just add the community update site url to Knime and select the scripting extensions from the list.

<br>

==Scripting language support==

=== R ===
The [http://www.r-project.org/ R] integration uses [http://rosuda.org/Rserve/ Rserve] as a back-end to communicate with your local R installation or one on a remote server. You can find a detailed description on how setup the back-end at the [[R server for knime|R-Server installation instructions]].


=== Python ===
The [http://www.python.org/ Python] integration supports Python 2.x (recommended version 2.7).
It runs either with a local Python installation or with centralized python server (see below). 
<br>
Be aware of the necessary modules:
*scipy 
*numpy 
*matplotlib
*ordereddict (for python version < 2.7)

[https://github.com/knime-mpicbg/knime-scripting/wiki/local-Python How to set the preferences with a local python installation]

To have a centralized and easy to maintain solution, there is the [https://github.com/knime-mpicbg/knime-scripting/wiki/Python-server-for-knime mpicbg-python] that can serve as an alternative back-end on a remote server. You can find a detailed description on how setup the backend [https://github.com/knime-mpicbg/knime-scripting/wiki/Python-server-for-knime here].

=== Groovy ===
[http://groovy.codehaus.org/ Groovy] is the dynamic version of Java. It can run locally and uses the same JVM as KNIME itself. In other words it does not need an additional back-end, the nodes alone do the trick.


=== MATLAB ===
The [http://www.mathworks.com/ MATLAB] integration uses [[Matlab server for knime|mpicbg-matlab]] as a backend to communicate with your local MATLAB installation or one on a remote server. You can find a detailed description on how setup the backend [[Matlab server for knime|here]].

<br>

== Scripting Templates ==
Our scripting framework is based on a template repository that contains rgg-templates along with description, categorization and optional previews (see screenshot). In contrast to similar products like RevoDeployR we've chosen a more simple but what we think more easy-to-use approach to deploy template collections. Templates are stored in plain text files that are supposed to follow a simple 3-fold header-description-templatecode schema. The desired template repository can be specified in the Knime preferences (iIndependenlty for each scripting language of course). By default the nodes link to template-files that focus on visualizations and processing-snippets used for HCS screening (Example: R plots, Example: R snippets). These templates supplement the HCS Tools. It is possible to hook in several template repository files at once.

<br>

[[http://idisk-srv1.mpi-cbg.de/knime/github-wiki/images/Templaterepository.png]]

<br>
===Public Template Repository of the MPI-CBG===
You can explore the current set of figure templates:

* [R plots](https://idisk.mpi-cbg.de/knime/scripting-gallery/R/R-plots.html)

Here there are a couple of example templates.<br> To use '''R''' templates set in ''KNIME &gt; Preferences &gt; KNIME &gt; R Scriping'' the following links in their respective field 

 https://raw.githubusercontent.com/knime-mpicbg/scripting-templates/master/knime-scripting-templates/R/figure-templates.txt
 https://raw.githubusercontent.com/knime-mpicbg/scripting-templates/master/knime-scripting-templates/R/snippet-templates.txt

To use '''Python''' templates set in ''KNIME &gt; Preferences &gt; KNIME &gt; Python Scriping'' the following links in their respective field 

 https://raw.githubusercontent.com/knime-mpicbg/scripting-templates/master/knime-scripting-templates/Python/figure-templates.txt
 https://raw.githubusercontent.com/knime-mpicbg/scripting-templates/master/knime-scripting-templates/Python/script-templates.txt

To use '''MATLAB''' templates set in ''KNIME &gt; Preferences &gt; KNIME &gt; Matlab Scriping'' the following links in their respective field 

 https://raw.githubusercontent.com/knime-mpicbg/scripting-templates/master/knime-scripting-templates/Matlab/figure-templates.txt
 https://raw.githubusercontent.com/knime-mpicbg/scripting-templates/master/knime-scripting-templates/Matlab/script-templates.txt

To use '''Groovy''' templates set in ''KNIME &gt; Preferences &gt; KNIME &gt; Groovy Scriping'' the following links in their respective field 

 https://raw.githubusercontent.com/knime-mpicbg/scripting-templates/master/knime-scripting-templates/Groovy/Groovy-templates.txt

===Creating Your own Templates===
To write your own templates you need to understand the concept the of the RGG-XML. The documentation, example and a "How to..." you can find on the '''[https://github.com/knime-mpicbg/knime-scripting/wiki/RGG-XML RGG-page]'''.





<br>

== License and Support ==

The scripting nodes are released under the GNU General Public License, Version 3 (including certain additional permissions according to Sec. 7 of the GPL Ver. 3).<br>Source code/SCM access is available/granted on request. So is the mpicbg-python module (Python back-end).


The MATLAB back-end, also called mpicbg-matlab, is Published under the [http://www.opensource.org/licenses/bsd-license.php BSD-License]. The user has to make absolutly sure to be confrom to the user licensce agreemen he has with Mathworks. Usually, to use the matlab nodes, a Network concurrent license for MATLAB is required for multiple people accessing it. 


Feel welcome to contact us ([mailto:antje.janosch@mpi-cbg.de Antje]) if you want to contribute to this project, have suggestions, found bugs, or want to tell us about your vision about how scripting languages might integrate into Knime<br>