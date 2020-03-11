Cucumber performance excepts a number of run time options.

* **Plans**
  * **Description:** Where your plan files are located.
  * **Command line prefix**: _p=, plans=_
* **Tags**
  * **Description:** Only run scenarios tagged with tags matching [TAG_EXPRESSION](https://cucumber.io/docs/cucumber/api/#tags).
  * **Command line prefix**: _t=, tags=_
* **Name**
  * **Description:** Only run scenarios whose names match [REGEXP](https://en.wikipedia.org/wiki/Regular_expression).
  * **Command line prefix**: _n=, name=_                 	   
* **Plugin**
  * **Description:**  Register a [plugin](https://github.com/mpinardi/cucumber-performance/wiki/Plugins)
  * **Command line prefix**: _pg=,[add-]plugin= PLUGIN[:PATH_OR_URL[|[DELIM][#NUM][DELIM][@DATE_FORMAT]...]EXTENSION]_
* **Monochrome**
  * **Description:** Turn on monochrome mode for formatter plugins.
  * **Command line prefix**: _monochrome_
* **Strict**
  * **Description:** Process errors into statistics.
  * **Command line prefix**: _no-strict_
* **Dry Run**
  * **Description:** Run without starting threads.
  * **Command line prefix**: _dryrun_
* **Fail Fast**
  * **Description:** Fail and stop a group after a scenario fails.
  * **Command line prefix**: _failfast_
* **Internationalization**
  * **Description:** List keywords for in a particular language.
  * **Command line prefix**:  _i18n=LANG_ Run with "--i18n help" to see all languages	
* **Help**
  * **Description:** Get help.
  * **Command line prefix**: _h, help_