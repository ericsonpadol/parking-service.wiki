# Setting up your environment variables

1. Go to your project folder and check the **.env** file. Make sure this parameters are populated correctly. This environment variables may vary per environment instances.

`DB_CONNECTION=mysql`
`DB_HOST=localhost`
`DB_PORT=3306`
`DB_DATABASE=db_parking`
`DB_USERNAME=root`
`DB_PASSWORD=admin`

2. Working with the artisan to check all your available `php artisan` commands, run this command on your terminal.
`php artisan list`

It will show the list of all artisan command, you might on your development.

3. To Create a new Model, Run this command `php artisan make:model <Model Name>`

4. To make a new Controller, Run this command `php artisan make:controller <Controller Name>`

5. To make a new Test Class, Run this command `php artisan make:test <Test Class Name>`

6. to check all registered routes, Run this command `php artisan route:list`