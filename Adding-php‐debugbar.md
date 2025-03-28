# Adding php-debugbar

## Install composer dependency

```bash
composer require --dev php-debugbar/php-debugbar
```

## Display the debugbar

Edit your index.php in the public folder
```php
// Add this line on top
use DebugBar\StandardDebugBar;

// after require the Composer autoloader, if not already loaded
require 'vendor/autoload.php';

// Add this
if(APPLICATION_ENV != 'prod' && APPLICATION_ENV != 'production' && APPLICATION_ENV != 'test') {
    $debugbar = new StandardDebugBar();
    $debugbarRenderer = $debugbar->getJavascriptRenderer();
    try {
        $debugbar->addCollector(new DebugBar\DataCollector\ExceptionsCollector());
        $debugbar->addCollector(new DebugBar\DataCollector\PDO\PDOCollector());
    } catch (Throwable $e) {
        // Do nothing
    }

    // Register in the view
    $view = new Zend_View();
    Zend_Registry::set('debugbarRenderer', $debugbarRenderer);

    // Add as a view variable through the ViewRenderer action helper
    $viewRenderer = Zend_Controller_Action_HelperBroker::getStaticHelper('ViewRenderer');
    if (null !== $viewRenderer->view) {
        $viewRenderer->view->debugbarRenderer = $debugbarRenderer;
    }
}
```

In the layout.phtml add this

Add this before your clousing </head> tag
```php
<?php
    
    if(APPLICATION_ENV != 'prod' && APPLICATION_ENV != 'production' && APPLICATION_ENV != 'test') {
        $debugbarRenderer = Zend_Registry::get('debugbarRenderer');
        $debugBarHead = $debugbarRenderer->renderHead();
        echo "<!-- DebugBar -->\n";
        echo $debugBarHead;
        echo "<!-- DebugBar -->";
    }
?>
</head>
```

And this before your </body>
<?php
if(APPLICATION_ENV != 'prod' && APPLICATION_ENV != 'production' && APPLICATION_ENV != 'test' && isset($debugbarRenderer)) {
    echo $debugbarRenderer->render();
}
?>
</body>

## Fix load phpdebugbar assets
Inside public folder create a symlink
```bash
cd public
ln -s ../vendor vendor 
```

You should see 
![Screenshot](https://raw.github.com/php-debugbar/php-debugbar/master/docs/screenshot.png)