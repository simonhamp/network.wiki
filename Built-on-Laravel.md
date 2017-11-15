# Built on Laravel

Network is built on top of Laravel. Laravel is a beautiful framework to work with. If you're familiar with Laravel, you'll no doubt find customising and extending Network super easy.

## Extendable by default

I'm building everything in Network to be extendable by default so that you can always override something or extend it, change the look and generally make it how you want it.

Laravel supports this really well. The Network service provider publishes almost every asset that it can, so it's super easy to customise, just run the `vendor:publish` command to see what happens:

```bash
$ php artisan vendor:publish
```