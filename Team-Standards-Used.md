# Versions
PHPStorm version 2020.3.3Our project will largely be built in Java 16. The project also contains a web-based component that will be built in PHP version 7.3.9 and JavaScript version ES5. The Java portion of the project will be built in IntelliJ IDEA version 2021.1, and the PHP portion of the project will be built in PHPStorm version 2020.3.3.

# Coding Standards
For Java standards, we are following the program style guide found in the appendix of Objects First with Java, with one exception. The full style guide is found here:
https://www.bluej.org/objects-first/styleguide.html



The one change we are making is to ignore rule 2.3, which states that opening “braces for classes and methods are alone on one line.” In our case, we will be following rule 2.4 for all code blocks, so that opening curly braces will never stand alone on one line. For example:

    Class SampleClass {
        //code here
    }

For the portion of the project that is built in PHP and JavaScript, we will be following the PHP-FIG’s PSR-2 coding style guide for PHP (available here: https://www.php-fig.org/psr/psr-2/) and the MDN Web Docs style guide for JavaScript (available here: https://developer.mozilla.org/en-US/docs/MDN/Guidelines/Code_guidelines/JavaScript).

# Comment Standards
Classes will include comments with Javadoc annotations, or inline comments for the portions of the project built in PHP & JavaScript. We will follow this format:
* `Description`
* `@author`
* `@version (the date)`
* `@param (parameters)`
* `@return (data type returned)`

# Security Requirements
To ensure the security of our users, we have agreed upon these password requirements:
1. may include any ASCII characters
1. have a minimum of 8 and a maximum 64 characters
1. are required to include at least one number, lowercase letter, uppercase letter, and special character

# Database ERD Naming Standards
* _Table names_ are all caps with underscores separating words:  `TABLE_NAME`
* _Primary keys_ will have **CamelCase** and `PK_` in front and `_ID` on end, ie:  `PK_NamedKey_ID`
* _Foreign keys_ will have **CamelCase** and `FK_` in front and `_ID` on end, ie:  `FK_NamedKey_ID`
* _Views_ and _cursors_ will have `VIEW_` and `CURS_`  in front and **CamelCase**
* All _attributes_ are **lowercase**

# Design Standards
To ensure unity with other PCC services, we will use the brand standard color palette as described in the style guide here: https://www.pcc.edu/web-services/style-guide/basics/color/



**We will use the brand standard colors in the following ways:**
- Turquoise: #008099, rgb(0, 128, 153)	-  buttons, tabs, clickable things
- Dark Turquoise: #00667a, rgb(0, 102, 122)	-  text links
- Amethyst:  #70485b, rgb(112, 72, 91)	-  visited links
- Sapphire: #263c53, rgb(38, 60, 83)		-  banners, headers, and sidebars

**We will use the brand standard neutral colors where otherwise appropriate:**
- Light Gray: #e9e9e9, rgb(233, 233, 233)
- Medium Gray: #c1c1c1, rgb(193, 193, 193)
- Dark Gray: #333333, rgb(51, 51, 51)
