工程规范：

项目中包含 config、data、libs、README、src文件夹，分别对应地图配置文件目录、源数据目录、第三方依赖库文件目录、文档目录、功能文件目录

index.html汇总了整个项目中的所有功能（bar chart、pie chart、pic chart、gdp chart、line chart），具体实现可以在src文件夹中找到对应功能

config目录包含所有功能中涵盖的地图配置文件

data目录包含所有功能实现涉及到的源数据

README目录包含项目中所有功能文档

第一种项目结构树

C:.
│  index.html
│
├─.ipynb_checkpoints
│      Untitled-checkpoint.ipynb
│
├─.vscode
│      settings.json
│
├─config
│      countries.json
│
├─data
│      gdp2018.csv
│      WorldCupMatches.csv
│      WorldCupPlayers.csv
│      WorldCups.csv
│
├─libs
│      d3.v7.min.js
│      topojson.min.js
│
├─README
│      3D Chart README.md
│      Bar Chart README.txt
│      Gdp Chart README.md
│      Pic Chart README.md
│      Pie Chart README.txt
│
└─src
        bar.html
        gdp.html
        index.html
        line.html
        pic.html
        pie.html

第二种项目结构树

C:.
├─.ipynb_checkpoints
├─.vscode
├─config
├─data
├─libs
├─README
└─src