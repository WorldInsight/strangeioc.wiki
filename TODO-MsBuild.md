
* currently the solutions are manually updated and not using helpful directives like

 ```
  <ItemGroup>
    <Compile Include="StrangeIoC\scripts\**\*.cs">
      <Link>StrangeIoC\%(RecursiveDir)\%(FileName)</Link>
    </Compile>
  </ItemGroup>
```

* NUnit should be included as NuGet package manager dep too

* the solution not builds clean DLLs with correct versions
 * no Properties maintained atm
 * Documentation should automatically get the same version as the code / DLL