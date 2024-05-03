
<h2>GALAHAD, a library of packages for nonlinear optimization</h2>

<p align="justify">
<strong>GALAHAD </strong>is an evolving library of modern Fortran packages, with C, Python and Matlab interfaces, for nonlinear optimization. It contains packages for general constrained and unconstrained optimization, linear and quadratic programming, nonlinear least-squares fitting and approximate global optimization, as well as those for solving a large variety of basic optimization subproblems. Since 2017, the library has been available as open-source software, initially  under <a href="https://www.gnu.org/licenses/lgpl-3.0">LGPL 3.0</a>, but now under the more permissive 
<a href="https://opensource.org/license/bsd-3-clause">BSD three-clause</a> licence.</p>

<!--
<p align="justify">
Linux and OSX users wishing to install with gcc/gfortran may install GALAHAD using the <a href="https://github.com/dpo/homebrew-cutest">Homebrew</a> package manager.</p>
-->

<p align="justify">
To use GALAHAD, you will need to install three packages, ARCHDefs,
GALAHAD and the HSL Archive. If you plan to use GALAHAD to solve problems
written as .SIF files, you will also need the package SIFDecode. If, in
addition, you plan to use the CUTEst interfaces to the GALAHAD&#39;s QP,
least-squares fitting and/or regularization routines, you will need
the package CUTEst; CUTEst is not necessary if you simply wish to use
LANCELOT B to solve problems written as .SIF files. If you are an academic
with a recognised academic email address, you may enhance the behaviour
of GALAHAD by obtaining additional relevant packages from HSL itself.</p>

<p align="justify">
To keep things simple, install all of the required packages in the same
directory:</p>

<ul>
	<li>To download ARCHDefs using svn,</li>
</ul>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; svn checkout --username anonymous <a href="http://github.com/ralna/ARCHDefs">https://github.com/ralna/ARCHDefs/trunk</a> ./archdefs</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (with a blank password if prompted), or, using git, </p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; git clone <a href="http://github.com/ralna/ARCHDefs">https://github.com/ralna/ARCHDefs</a> ./archdefs</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; or go to the web page&nbsp;</p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;<a href="https://github.com/optimizers/archdefs-mirror/releases">https://github.com/optimizers/archdefs-mirror/releases</a></p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;and download/unpack one of the available&nbsp;stable zip or tar bundles.</p>

<ul>
	<li>To download GALAHAD using svn,</li>
</ul>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; svn checkout --username anonymous <a href="http://github.com/ralna/GALAHAD">https://github.com/ralna/GALAHAD/trunk</a> ./galahad</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (with a blank password if prompted), or, using git, </p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; git clone <a href="http://github.com/ralna/GALAHAD">https://github.com/ralna/GALAHAD</a> ./galahad</p>

<ul>
	<li>To obtain the required HSL Archive files, go to</li>
</ul>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    <a href="http://www.hsl.rl.ac.uk/download/hslarchive-galahad/latest">http://www.hsl.rl.ac.uk/download/hslarchive-galahad/latest</a>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
complete the download form, and obtain a zip/tar.gz bundle immediately by email.</p>

<ul>
	<li>To download SIFDecode using svn,</li>
</ul>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; svn checkout --username anonymous <a href="http://github.com/ralna/SIFDecode">https://github.com/ralna/SIFDecode/trunk</a> ./sifdecode</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (with a blank password if prompted), or, using git, </p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; git clone <a href="http://github.com/ralna/SIFDecode">https://github.com/ralna/SIFDecode</a> ./sifdecode</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; or go to the web page&nbsp;</p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a href="https://github.com/optimizers/sifdecode-mirror/releases">https://github.com/optimizers/sifdecode-mirror/releases</a></p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;and download/unpack one of the available stable zip or tar bundles.</p>

<ul>
	<li>To download CUTEst using svn,</li>
</ul>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; svn checkout --username anonymous <a href="http://github.com/ralna/CUTEst">https://github.com/ralna/CUTEst/trunk</a> ./cutest</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (with a blank password if prompted), or, using git, </p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; git clone <a href="http://github.com/ralna/CUTEst">https://github.com/ralna/CUTEst</a> ./cutest</p>

<p align="justify">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; or go to the web page</p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a href="https://github.com/optimizers/cutest-mirror/releases">https://github.com/optimizers/cutest-mirror/releases</a></p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; and download/unpack one of the available stable zip or tar bundles.</p>

<ul>
	<li>Finally, to obtain the optional HSL files if you are an academic, go to</li>
</ul>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    <a href="http://www.hsl.rl.ac.uk/download/hsl-galahad/latest/d">http://www.hsl.rl.ac.uk/download/hsl-galahad/latest/d</a>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
complete the download form, wait to be authorized and obtain a zip/tar.gz bundle by email.</p>


<p align="justify">
Now follow the instructions in the <a href="https://raw.githubusercontent.com/ralna/GALAHAD/master/doc/README">./galahad/README</a> file.</p>

<p align="justify">
Documentation is available <a href="https://ralna.github.io/galahad_docs/">here</a>.
