Short guide on what you should include in an OpenSIPS bug report on GitHub

### Minimally required troubleshooting info

* output of `opensips -V`. We constantly push fixes to all supported branches - knowing the version helps us isolate the problem faster.

### Any of the following will help us understand the problem better

* a full gdb backtrace. Tips:
  * open the corefile with `gdb opensips path/to/corefile`
  * `bt full`
* relevant OpenSIPS logs. The higher logging level, the better (ideally DEBUG level or `log_level = 4`)
* your way of using the OpenSIPS scripting language, or relevant parts of it. If privacy is a concern, you may email these details to bogdan@opensips.org, razvan@opensips.org or liviu@opensips.org.