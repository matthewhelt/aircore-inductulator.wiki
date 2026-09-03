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


## References

Prior to starting on a software solution much searching and reading was done, here's some items I kept in my notebooks for reference:

[Homebrew Your Own Inductors!](https://www.arrl.org/files/file/Technology/tis/info/pdf/9708033.pdf) by Robert H. Johns, W3JIP. Published in QST, August 1997. This is the article that started it - and introduced Wheeler formula. This article touches on techniques for larger inductor construction using readily available materials. 

[PE2BZ notes on Wheeler's Formulas](https://pe2bz.philpem.me.uk/Power/-%20-%20Power-Design%20-%20-/HighVoltage/wheeler.htm) PE2BZ has published notes on study of another useful book, High Voltage Lab Techniques - linked below.

[High Voltage Laboratory Technique by Craggs JD](https://archive.org/details/dli.ernet.242834) is not a modern reference - this was published in 1954. The techniques may have been supplanted - but the direct simplicity of the circuits, techniques, and measurements described help develop an intuitive understanding of physical AC/RF apparatus.



