### Tips/Standards

* Remove any hardcoded values and ensure that all filter data is loaded from database
* Use templates in html for reducing the instances of same code
* Specify errors in catch block. In case there is no error, then use ';'
* Remove any unnecessary files/images/scripts 
* Maintain a separate folder for any testing code
* Unused local variables, additional blank lines should be removed
* For any exceptions where no action has to be taken, ';' should be used instead of blanks:
```
try{
  ...
}
catch(Exception e) {
  ;
}
```