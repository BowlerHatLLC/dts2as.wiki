## Error: Could not create SWC file. The generated ActionScript contains compile-time errors.

This error usually indicates that `dts2as` has encountered some TypeScript syntax that it does not recognize. Please [report a bug](https://github.com/BowlerHatLLC/dts2as/issues) on Github. Be sure to include a link to download the d.ts file that you passed to `dts2as`, along with the command line arguments that you specified.

As a workaround, you may be able to modify the generated ActionScript and compile it manually. You can use the `--outDir` command line argument to save the generated ActionScript to the file system. Please be aware that the generated ActionScript may contain a number of warnings related to the `undefined` keyword. These may be safely ignored.