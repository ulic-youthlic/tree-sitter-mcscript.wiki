1. Add grammar source to your helix language configuation.  
    Basically, you need open your `languuages.toml` and add the following text into it:
    ```toml
    [[language]]
    name = "mcscript"
    scope = "source.mcscript"
    file-types = ["mcs"]
    indent = { tab-width = 4, unit = "    " }
    [[grammar]]
    name = "mcscript"
    source = { git = "https://github.com/ulic-youthlic/tree-sitter-mcscript/", rev = "<rev>" }
    ```
    > Replace `<rev>` with the full hash value of the latest branch.  
    > Visit the [commits page](https://github.com/ulic-youthlic/tree-sitter-mcscript/commits/main/) to get it.  
2. Build tree-sitter lib.
    ```
    $ hx -g fetch
    $ hx -g build
    ```
3. Add queries file in runtime. (Can't find that? Seeing [this](https://github.com/helix-editor/helix/wiki/Troubleshooting#missing-syntax-highlighting) may be helpful.)
    1. create language query directory in `runtime/queries`.
    ```
    $ mkdir runtime/queries/mcscript
    ```
    2. Download [query files](https://github.com/ulic-youthlic/tree-sitter-mcscript/tree/main/queries) and put into the directory.
4. Now you can open a mcscript source file with `hx`, and see all the highlights work well.