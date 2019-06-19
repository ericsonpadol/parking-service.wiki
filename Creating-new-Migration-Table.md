# How to create new migration table.

We can use the artisan migration, so laravel can create the database table for us complete with indexes, foreign keys and relations.

To do this, run this command.

`php artisan make:migration <Migration Name>`

_C:\www\htdocs\parking-service\database\migrations_ if you will go on that path you will notice it will create your migration file.

it will create 2 functions for your migration.

This function is designed to create your table. you can design your table here.
> `public function up()`
>     `{`
>         `Schema::create('vehicles', function (Blueprint $table) {`
>             `$table->increments('id');`
>             `$table->string('plate_number')`
>                 `->unique();`
>             `$table->string('color');`
>             `$table->string('model');`
>             `$table->string('brand');`
>             `$table->text('image_uri')->nullable();`
>             `$table->integer('user_id')`
>                 `->unsigned();`
>             `$table->foreign('user_id')`
>                 `->references('id')`
>                 `->on('users');`
>             `$table->timestamps();`
>             `$table->softDeletes();`
>         `});`
>     `}`

This function is designed to drop your table.
> `public function down()`
>     `{`
>         `Schema::drop('vehicles');`
>     `}`

Reference Link: https://laravel.com/docs/5.2/migrations