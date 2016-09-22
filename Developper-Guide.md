# Developper Guide

## How it works

### "Routing"
The request is redirected from the main folder through [.htaccess](https://github.com/Tym17/SerieLast/blob/master/.htaccess) to the public folder where [public/.htaccess](https://github.com/Tym17/SerieLast/blob/master/public/.htaccess) either let the request hit an existing file in this directory or hit [public/index.php](https://github.com/Tym17/SerieLast/blob/master/public/index.php) and passing it the link's route.

[public/index.php](https://github.com/Tym17/SerieLast/blob/master/public/index.php) will then call [library/bootstrap.php](https://github.com/Tym17/SerieLast/blob/master/library/bootstrap.php). *Bootstrap.php* contains the automatic class loading function and include the main config file ([config/config.php](https://github.com/Tym17/SerieLast/blob/master/config/config.php)) and [library/init.php](https://github.com/Tym17/SerieLast/blob/master/library/init.php) which will determine which Controller to call depending on the URL that has been passed to [public/index.php](https://github.com/Tym17/SerieLast/blob/master/public/index.php) by following this scheme: `your-site.com/${CONTROLLER}/${FUNCTION}/${ARG}/.../${ARG}` (Will result in `CONTROLLER->FUNCTION();` being called).

### Controller life cycle
When a Controller is created it have an instance of [library/Template.php](https://github.com/Tym17/SerieLast/blob/master/library/Template.php) which will determine which files to include from the **Views** depending on which function of the controller has been called or any settings that has been changed inside the controller.

The template will also transmit to the **.phtml* files called the different values that the controller has passed to him by `$this->set('variable_name', 'value');` (This will allow the view files to call `$variable_name`). 

The rendering process only begins when the controller is about to get destroyed.