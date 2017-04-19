簡單介紹下Angular, 從AngularJs 1.x 在2016年9月正式公佈Angular 2 并在 2017年3月又公佈 Angular 4 的消息！

其實Angular 2 & Angular 4 其實是一樣的 framework 衹是因爲一些大幅度的更新直接把 version 變成 4.

但是 AngularJs 1.x 跟 現在講的 Angular 2 / 4 實際上是不一樣的 framework.

如果想要瞭解更多 Angular 的話可以到這裏去做更多的瞭解:

**1. 没有Angular 3，下一个Angular主版本将是Angular 4**

http://www.infoq.com/cn/news/2016/12/angular-4

**2. Angular 4 (Angular 2最近的更新版) – 完整指南**

https://softnshare.wordpress.com/2017/03/28/angular4/

**3. Angular 2 升级 Angular 4 历程**

http://www.jianshu.com/p/75c19d67d7f8

這裏衹會説明如何快速開始 Angular 4！

在開始之前先説明這邊有兩種方式，一個是通過 Angular CLI、另一個是通過 Angular Seed。

但是在這裏衹會提到 Angular CLI 的部分， 

至於 Angular Seed 的部分我個人還沒有很深入去看這個東西

衹是稍微帶過而已，等我研究過後再跟大家分享。

那麽下面我們直接開始吧！

# Pre-Condition: 

在正式開始之前，請確認你已經下載了 **Node Js** 并且是最新本版:

> Node: v6.10.2

> NPM: v3.10.10

如果沒有的話，大家可以到通過這個 link 來下載並安裝 https://nodejs.org/en/

如果想要確認自己安裝的 version 的話，可以快捷 win + R 輸入 cmd + Enter

`node -v` and `npm -v` 來確認 installed 的 version

# Step 1: Install Angular Cli

`npm install -g @angular/cli`

Angular CLI 能夠快速幫助新手們建立Project，老鳥請經過~
瞭解更多Angular CLI http://www.jianshu.com/p/cba3fa12f0a3

`ng -v`

檢測目前安裝版本。

# Step 2: 建立一個心得 Project

`ng new ng4-playground`

ng new ng4-playground 會幫你是建立一個新 Folder 然後再建立一個新的 Project 在指定的 Folder 裏面。

# Step 3: Install Angular 相關的 Packages/Components

`npm install @angular/common@next @angular/compiler@next @angular/compiler-cli@next @angular/core@next @angular/forms@next @angular/http@next @angular/platform-browser@next @angular/platform-browser-dynamic@next @angular/platform-server@next @angular/router@next @angular/animations@next --save`

這裏主要是 Instal Angular Packages/Components

# Step 4: Install Typescript

`npm install typescript@2.2.1 --save`

其實 Typescript 不衹是 Angular 使用而已其他 javascript framework 

也漸漸地開始使用 Typescript. 因爲它能夠解決一些 javascript 遇到的問題，

其中最主要的是你能夠在 typescript 定義 variable 的 data type。

然後 typescript 在 coding 完成后，最後還是會 compile 成 javascript， 

所以完全不必擔心 browser 不支援的問題。

# Step 5: Build & Run Project

`ng serve`

最後 ng-serve 會幫助你 build 指定的 project 並開始一個 web server

然後你就可以在你的 browser 輸入 `http://localhost:4200/` 簡單的 Angular4 Project 就完成了！





