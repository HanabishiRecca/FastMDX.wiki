The API is simple.

Load desired model from file using MDX class instance:

```cs
using FastMDX;
...
var mdx = new MDX("footman.mdx");
```

Then you can access model's properties. For example, let's change a texture path:
```cs
Console.WriteLine(mdx.Textures[0].Name);
// Textures\Footman.blp

mdx.Textures[0].Name = "Textures\\Footman1.blp";
```

And now save the changes:
```cs
mdx.SaveToFile("footman.new.mdx");
```

Result:

![Result](https://i.ibb.co/9Njcc9Y/image.png)

***

There are plenty of properties and subproperties in the MDX file.

Sorry for the lack of documentation. For now you can use IntelliSense tips to navigate.