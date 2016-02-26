#### Dingo Api

Dingo Api是一个强大的laravel API编写工具, 使用它，可以更加规范和方便地编写API，节约大量开发时间。[Dingo Api](https://github.com/dingo/api)

**配置** 

该Laravel5.2框架已经安装并配置好了Dingo Api，在使用过程中，你可以修改.env文件中的以下配置

`API_STANDARDS_TREE=vnd`

`API_PREFIX=api`

`API_VERSION=v1`

`API_DEBUG=true`

具体配置详情，请参考[dingo api configuration](https://github.com/dingo/api/wiki/Configuration)

**使用** 

在app/Http/routes.php文件中注册以下路由

```
/*
 * Include  Routes
 */

$root_dir = '/var/www/dingo/app/Api/';
$api = app('Dingo\Api\Routing\Router');

// V1
require_once $root_dir.'V1/routes.php';
```

在app目录下新建Api/V1文件夹，在V1文件夹下新建routes.php文件，写入以下内容

```
$api->version('v1', function ($api) {
    $api->group(['namespace' => 'App\Api\V1\Controllers'], function($api) {
        /*
         * include controller routes
         */

        $dir = '/var/www/dingo/app/Api/V1/Controllers/';
      
        // User Controller Routes
        require_once $dir.'User/routes.php';
    }); 
});
```

在V1文件夹下新建Controllers文件夹，在Controllers文件夹下新建BaseController.php文件

```
<?php

namespace  App\Api\V1\Controllers;

use App\Http\Controllers\Controller;
use Dingo\Api\Routing\Helpers;

class BaseController extends Controller {
    use Helpers;
}

```

在Controllers文件夹下新建User文件夹，在User文件夹下新建routes.php文件

```
/*
 * User Controller Routes
 *
 */

$api->get('/users/all', 'User\UserController@show');
```

至此，路由注册完毕，过程中，将路由分割到了各个控制器中，目地是为了更方便维护。

在User文件夹下新建UserController.php文件，继承BaseController

```
<?php

namespace App\Api\V1\Controllers\User;

use App\Api\V1\Controllers\BaseController;
use App\User;
class UserController extends BaseController {
    public function show() {
        $users =  User::all();
        return $users;
    }
}
```

在浏览器打开www.example.com/api/users/all，如果能够得到想要的，则路由注册成功。