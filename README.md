# Uke preset builder

Design and share effects presets for an electric ukulele, live at <https://uke.dayjob.dev>.

The page runs the ukulele's own effects, menu and screen code, compiled to WebAssembly. Pluck its strings or play your own instrument through it, adjust the settings, and share a preset as a link. The preset travels inside the link, so there are no accounts and nothing is stored on a server.

In Chrome or Edge on a computer, it can also load presets into the ukulele over USB.

`index.html` is the whole site. It's generated from the instrument's firmware, so changes made here are overwritten by the next build.

## Licenses

The chorus, tremolo and delay line come from [DaisySP](https://github.com/electro-smith/DaisySP), under the MIT license. The screen lettering is drawn from Lato, under the SIL Open Font License. The full notices are in the page's footer.
