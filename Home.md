# 如何安装和导入Ionic
## 你还可以查看我们的谷歌网盘，里面有图文介绍
1. `npm install -g ionic@latest`
2. `ionic start myapp --type ionic1`
3. Now go into the newly created **myapp** directory, and you will see directory called **www** inside.
**Delete everything inside** of the **www** folder, and move the unzipped files and folders from STEP 1 into the **www** folder. The directory structure should look like

4. Next, move the directory called **SCSS-MOVEME** up one directory, and rename it to **scss**. This directory should now sit side-by-side with the **www** directory.
Now, run the command **npm install** from directly inside the **myapp** folder. This will install **gulp.js** and a few handy tasks, such as **gulp-sass** and **gulp-minify-css**.

5. Finally, in the **ionic.config.json** file, add the JavaScript property **"gulpStartupTasks": ["sass", "watch"]**

[谷歌云盘细节链接](https://docs.google.com/document/d/1ifRDpswf_Slt6VKf9C1_RfWWfr86BalqFIJpQPpjC5I/edit#)