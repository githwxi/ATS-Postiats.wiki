Welcome to the wiki for ATS2.

The most recent released version of ATS2 is ATS2-0.4.1.

The programming language ATS is a statically typed language with a type system rooted in the framework Applied Type System. ATS unifies implementation with formal specification by accommodating a programmer-centric approach to program verification: How do we know a program being implemented correctly? We ask the programmer to demonstrate it with a proof.

ATS2 is implemented in ATS1, which is implemented in itself. The compiler for ATS2 is given the name ATS-Postiats, and it is currently containing about 180K lines of code.

The official website of ATS is at [http://ats-lang.org][1], which is built using ATS itself. For a thorough introduction to ATS, please see the book *[Introduction to Programming in ATS][3]* and *[A Tutorial on Programming Features in ATS][4]*. Also, there is a [google-group-forum][2] for discussing any and all of the issues on or related to ATS.

This wiki contains the following pages.

- [[Frequently asked questions|Frequently asked questions]].
- [[Building and installing|Building and installing]].
- [[Editors and IDEs|editors]]
- ATS code style: [[style guide|Style guide]], detecting and avoiding [[memory leaks|Memory leaks]], [[code optimization|Code optimization]], [[design patterns|Design patterns]].
- Language reference: [[built-in operators|Built-in operators]], [[dependent types|Dependent types]], [[linear types|Linear types]], [[error messages|Error messages]], [[features|features]].
- Library reference: [[ATSLIB|ATSLIB]], [[contrib|contrib]], [[built-in datatypes|Built-in datatypes]], [[built-in functions|Built-in functions]], [[input and output|Input and output]], [[scientific computing|Scientific Computing]], and [[contributed libraries|Contributed Libraries]].
- Debug: with [[assertloc]], [[$showtype]] and [[GDB]].
- Extensions: [[writing interfaces to C libraries|Writing interfaces to C libraries]], [[ATS/LF|ATSLF]] (theorem proving).
- ATS internals: [[built-in constraint solving|Built-in constraint solving]], [[stack and heap allocation|Stack and heap allocation]], [[internal types|Internal types]].
- Information on specific [[keywords|keywords]] and terminology in ATS: [[char|char]], [[dataviewtype|dataviewtype]], [[overload|overload]], [[sort|sort]], [[type|type]].
- Wiki [[TODO|TODO]]: A list of wiki pages that need the most help.
- [[Docker image generation and deployment|Docker Image Generation and Deployment]]
- [[Other languages|Other languages]].

Also of interest:
 - [ATS questions on StackOverflow](https://stackoverflow.com/questions/tagged/ats?sort=newest) and how to [subscribe](https://www.google.com/url?q=https%3A%2F%2Fmeta.stackexchange.com%2Fquestions%2F121206%2Fhow-do-i-follow-a-tag&sa=D&sntz=1&usg=AFQjCNFv3Dakam3Lw3XKiApiTDNLDl-vLA)
 - [ATS repositories on GitHub](https://github.com/search?utf8=%E2%9C%93&q=language%3AATS&type=Repositories&ref=advsearch&l=ATS&l=)

For the first version of ATS, there is a largely unmaintained [wiki][5].

ATS2 is distributed under the GNU General Public License version 3 (GPLv3), or any later version.

[1]: http://www.ats-lang.org/
[2]: https://groups.google.com/forum/#!forum/ats-lang-users
[3]: http://ats-lang.sourceforge.net/DOCUMENT/INT2PROGINATS/HTML/INT2PROGINATS-BOOK.html
[4]: http://ats-lang.sourceforge.net/DOCUMENT/ATS2TUTORIAL/HTML/ATS2TUTORIAL-BOOK.html
[5]: https://sourceforge.net/p/ats-lang/wiki/Home/