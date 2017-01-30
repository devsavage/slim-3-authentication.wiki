## Add a new controller
Inside your project folder, run:
```bash
$ php forge make:controller ExampleController
```

This will create a new controller like this:
```php
<?php
namespace App\Http\Controllers;

use App\Http\Controllers\Controller;

class ExampleController extends Controller
{
    //
}
```