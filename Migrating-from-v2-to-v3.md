Notes:

.generate() -> .getAsStream() + .getAsBuffer() + .getAsRaw()
.localize() -> Translations required
Removal of DEBUG dependency
do-not-zip instead of yazl
More throws for all
Support for PKPasses


I'm always happy when I can release a new major of passkit-generator because I know that every time I learn new things and bring my contribution to open-source community and bring value to those who are trusting passkit-generator to generate their passes. But this value, we must acknowledge, might come with pain. So, after 2 years, here we go again with another migration guide that will help you to transform your code and understand the biggest changes.
For any doubt, feel free to open a topic in Discussions.

---

## Factory vs Constructor, 0 - 1

After several thoughts, it has been decided that a pass instance should have been *always* synchronous. Using the factory pattern wasn't suitable for this project. For this reason, we went back to a constructor-based approach.

Also, `Pass` class has been renamed to `PKPass`, to conform better to Apple's naming.

_Overrides_, in terms of naming, also have been renamed to a more generic _props_.

```diff
- await createPass({
-   model: { <buffers map> },
-   certificates: { <certificates },
-   overrides: { <overrides> }
- });
+ new PKPass(
+  { <buffers map> },
+  { <certificates> },
+  { <props> }
+ );
```

Of course, changing such an interface change would have left us without the possibility to directly read a model from the File System. So, I decided to seize the opportunity and create a "shared" _static_ method `PKPass.from` to import a pass from an _external source_.

These "external sources" at the time of writing, are two:

 - Model from the file system (template)
 - Another PKPass to be cloned and used as a template

```diff
- await createPass({
-   model: "path/to/your/model/fs.pass",
-   certificates: { ... },
-   overrides: { ... }
- });
+ PKPass.from({
+   model: "path/to/your/model/fs.pass",
+   certificates: { ... }
+ }, { <additional props> });
```

The introduction of `PKPass.from` allowed us also to ditch AbstractModels in favor of just one class.

```diff
- const pass = await createPass(aPreviouslyCreatedAbstractModel, { <additional buffers> }, { <additional missing data> });
+ const pass = PKPass.from(
+   new PKPass(
+     { <base buffers> },
+     { <base certificates> },
+     { <base props> }
+   ),
+   { <additional props> }
+ );
```

When using an AbstractModel, all the files must have been already known at creation time or added later through `createPass`'s parameter `additionalBuffers`. This is no longer the case, because, as long as the pass is not locked (we'll talk about this later), new files can always be added through a new instance method `.addBuffer`, which accepts a file path (e.g. `pass.json` or `en.lproj/thumbnail@2x.png`) and file's buffer.

```typescript
pass.addBuffer("icon@2x.png", Buffer.alloc(0));
```

The creation of `addBuffer` allowed the library to unlock a very great power: creating a pass without the need of having a `pass.json` ready. You can add it whenever you are ready... or not add it at all! In fact, if pass.json is added through this method, internally it will be saved as an empty buffer, and all its props will be validated and merged with current props (accessible through getter `.props`). Therefore, if you set all the properties you need without adding a `pass.json` first, one will be generated when the pass will get locked. Isn't this great? Who cares about `pass.json`? Let libraries handle such aspects! 🚀🚀🚀

Another note (last one in this section, I promise) is the following: what happens if you create a folder model without a `pass.json` and import it with `PKPass.from`? Well, for that there's (as you can see above) a second optional parameter, that will let you specify all the additional props you will need at that time... at least those should be known when a pass is created from a different source.

For Typescript users (and lovers, like me), now the package exports a few types outside the main class. You are invited to look at the .d.ts files for this.

---

## Renamed and changed methods

Some methods have been renamed to improve their role:

```typescript
.nfc() -> .setNFC();
.barcodes() -> .setBarcodes();
.barcode() -> Removed (see note below);
.locations() -> .setLocations();
.beacons() -> .setBeacons();
.expirationDate() -> .setExpirationDate()
.relevantDate() -> .setRelevantDate()
.void() -> Removed (see note below)
.generate() -> Removed and replaced (see note below)
```

### Barcodes

Since `barcode` property is deprecated, the method `.barcode`, which allowed to select a fallback value among those set through `.barcodes()`, has been removed to encourage to moving to the usage of barcodes.

### Void

Since `voided` property wasn't a property that required any sort of validation (in fact, it is a boolean), the method `.void` has been removed.
Now, to create a voided pass, you can provide `voided` property when creating a pass, in the props.

### Generate



.generate() -> .getAsStream() + .getAsBuffer() + .getAsRaw()



