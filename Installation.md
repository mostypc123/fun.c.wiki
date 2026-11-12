
We use the horrible meson build system. 
  
To use fun.c in another meson project, create the `subprojects/` folder in the root of your project. In this folder create a file called `func.wrap`:

```ini
[wrap-git]
url = https://github.com/mostypc123/fun.c.git
revision = master
depth = 1
```

Then in your `meson.build`, add this:

```meson
fun_proj = subproject('func', default_options: ['default_library=shared'])
fun_dep = fun_proj.get_variable('func_dep')
```

You can now use the `fun_dep` dependency, for example:

```meson
executable('helloworld',
  'src/main.c',
  dependencies: [fun_dep],
  install: true)
```
