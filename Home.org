For making new documentations with apidoc,
must following some steps. Below that steps : 
1. install api doc on npm, with this command "npm install apidoc -g".
   That module will save in roaming users(OS) and can use it every time we want.
   Without internet connection.
2. copy example file like header.md, footer.md and apidoc.json to our api controllers or routes.
3. edit it, for adapt with our api purpose.
4. making doc with comman apidoc -i your/dir/controllers -o your/output/api/docs
5. api docs will generated in your/output/api/docs/index.html
6. we can run index.html when the first api accessed/
7. done !!