# Aircore-Inductulator

_a nod to the noble art of incabulation_


## Requirements and Build

This tool was written in C using the C17 dialect as implemented in GNU GCC. It will compile and run on most Linux systems using this tool kit.

You will need these packages, the names may differ depending on the distribution: `build-essential`, `cmake`, `gcc`

No other platforms have been tested; it might compile with clang but will not work with MSVC.  


## Usage

Check the readme - this file contains the most immediate information relevant to the build & use of this tool.


## Physical Validation

This tool was written to aid in the physical construction of RF transformer networks using air core inductors. The first inductors I produced were designed using online calculator tools and scattered notes - the resulting product was poor with the process demanding refinement. Here we test the real-world results of inductors constructed with this tools guidance, our goal is to either validate the tool accuracy or identify issues.

* 385 uH, for a 144MHz pass-band butterworth circuit


## References and Resources

Prior to starting on a software solution much searching and reading was done, here's some items I kept in my notebooks for reference:

 * [Homebrew Your Own Inductors!](https://www.arrl.org/files/file/Technology/tis/info/pdf/9708033.pdf) by Robert H. Johns, W3JIP. Published in QST, August 1997. This is the article that started it - and introduced Wheeler formula. This article touches on techniques for larger inductor construction using readily available materials. 

 * [H. A. Wheeler, "Simple Inductance Formulas for Radio Coils", Proc. IRE 16(10), 1928.](https://ieeexplore.ieee.org/document/1669896) Obnoxiously paywalled by IEEE, there are other sources out there!

 * [PE2BZ notes on Wheeler's Formulas](https://pe2bz.philpem.me.uk/Power/-%20-%20Power-Design%20-%20-/HighVoltage/wheeler.htm) PE2BZ has published notes on study of another useful book, High Voltage Lab Techniques - linked below.

 * [High Voltage Laboratory Technique by Craggs JD](https://archive.org/details/dli.ernet.242834) is not a modern reference - this was published in 1954. The techniques may have been supplanted - but the direct simplicity of the circuits, techniques, and measurements described help develop an intuitive understanding of physical AC/RF apparatus.

* [E. B. Rosa, "The Self and Mutual Inductances of Linear Conductors", Bulletin
  of the Bureau of Standards 4(2), 1908.](https://www.scirp.org/journal/paperinformation?paperid=29914)

* [F. W. Grover, *Inductance Calculations: Working Formulas and Tables*, Dover,](https://nvlpubs.nist.gov/nistpubs/ScientificPapers/nbsscientificpaper468vol18p737_A2b.pdf)
  1946 (Nagaoka's coefficient, table 36).

* [M. Abramowitz and I. Stegun, *Handbook of Mathematical Functions*, section
  17.6 (AGM evaluation of elliptic integrals).](https://personal.math.ubc.ca/~cbm/aands/frameindex.htm)

* [Single Layer Air-Core Coil Inductance Calculator by Martin E. Meserve, K7MEM](https://www.k7mem.com/Ind_Coil_Ind_Calc.html) K7MEMs [online electronic notebook](https://www.k7mem.com/index.html) is a fantastic resource all around.

