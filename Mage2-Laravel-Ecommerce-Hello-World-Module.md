# Mage2 Laravel Ecommerce Hello World Module

Step1: Create Appropriate Folders as shown in Image Here


![Folder Stucture Mage2 Module Laravel Ecommerce](https://drive.google.com/uc?export=view&id=0B1BSnvsFGc2JX3NTb2U0MWs4eVk)

Step2: Create a file Called module.yaml into config/module.yaml
```    
    name        : Mage2 Hello World
    identifier  : mage2-helloworld
    description : Mage2 Hello World Modules
    enable      : true
``` 

Step3: Create a module.php file base path (as shown in above image)

```
<?php

namespace Mage2\HelloWorld;

use Illuminate\Support\Facades\View;
use Mage2\Framework\Support\BaseModule;
use Mage2\Framework\Module\Facades\Module as ModuleFacade;
use Illuminate\Support\Facades\File;
use Symfony\Component\Yaml\Yaml;

class Module extends BaseModule {

    /**
     *
     * Module Name Variable
     * @var name
     *
     */
    protected $name = NULL;

    /**
     *
     * Module Odentifier  Variable
     * @var identifier
     *
     */
    protected $identifier = NULL;
    /**
     *
     * Module Description Variable
     * @var description
     *
     */
    protected $description = NULL;

    /**
     *
     * Module Enable Variable
     * @var enable
     *
     */
    protected $enable = NULL;

    /**
     * Indicates if loading of the provider is deferred.
     *
     * @var bool
     */
    //protected $defer = true;
    /**
     * Bootstrap any application services.
     *
     * @return void
     */
    public function boot() {
        $this->registerModule();
    }

    /**
     * Register any application services.
     *
     * @return void
     */
    public function register() {
        $this->registerModuleYamlFile(__DIR__ . DIRECTORY_SEPARATOR . 'config' . DIRECTORY_SEPARATOR . 'module.yaml');
        $this->mapWebRoutes();
        $this->registerViewPath();
    }


    /**
     * Define the "web" routes for the application.
     *
     * These routes all receive session state, CSRF protection, etc.
     *
     * @param \Illuminate\Routing\Router $router
     *
     * @return void
     */
    protected function mapWebRoutes() {
        require __DIR__ . '/routes/web.php';
    }

    protected function registerViewPath() {
        View::addLocation(__DIR__ . '/views');
    }

    public function registerModule() {
        ModuleFacade::put($this->getIdentifier(), $this);
    }

    public function getNameSpace() {
        return __NAMESPACE__;
    }
    
    public function getPath() {
        return __DIR__;
    }

}
```

Step4: Create a route File called web.php file into routes/web.php

```
Route::group(['middleware' => ['web'], 'namespace' => "Mage2\HelloWorld\Controllers"], function () {

    Route::get('/helloworld', ['as' => 'contact-us.get', 'uses' => 'IndexController@index']);

});

```

Step5: Create a Controller called Indexcontroller into Controller/IndexController.php

```
<?php

namespace Mage2\HelloWorld\Controllers;

use Mage2\Framework\System\Controllers\Controller;

class IndexController extends Controller
{
    public function index()
    {
        return view('helloworld.index');
    }

}

```

Last Step6: Create Viewfile called index.blade.php into views/helloworld/index.blade.php

```
@extends('layouts.app')

@section('content')
    <div class="row">
        <div class="col-md-12">
            <div class="panel panel-default">
                <div class="panel-heading">
                    Hello World
                </div>
                <div class="panel-body">
                    Hello World Panel Content
                </div>
            </div>
        </div>
    </div>
@endsection


```