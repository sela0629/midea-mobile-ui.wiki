【介绍】
1. 采用BEM命名方式。
2. 使用VUE命令行搭建，Vue2.0版本。
3. 目前所做UI组件。（有些样式是参考weui或者mint-ui）

![](https://github.com/sela0629/midea-mobile-ui/blob/master/wiki/img/1.png)

4. 使用例子
都有详细的demo，按照相应配置即可。比如用Header举个例子。

```html
<!-- S Header模板 -->

    <!-- 固定在顶部 -->
    <headerTpl posMode="fix" backMode="back" backContent="返回">固定在顶部</headerTpl>

    <!-- 普通样式，不含<图标；含<图标加个修饰符 midea-header_back(默认没有返回图标) 应该加在头部 -->
    <headerTpl backContent="返回">标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，</headerTpl>

     <!-- 有返回图标样式 -->
    <headerTpl backMode="back" backContent="返回">标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，</headerTpl>

     <!-- 有返回图标样式+ft 编辑按钮 -->
    <headerTpl backMode="back" backContent="返回" :right="header.right">标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，</headerTpl>

    <!-- 左侧无文字,仅图标+ft 编辑按钮 -->
    <headerTpl backMode="back">标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，</headerTpl>

    <!-- 左侧无文字,无图标+ft 编辑按钮 -->
    <headerTpl>标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，标题过长会隐藏后面内容，</headerTpl>

     <!-- 自定义左侧和右侧内容 -->
    <headerTpl headerMode="diy" :left="diyHeader.left" :right="diyHeader.right">我是自定义，自定义哈哈哈哈哈哈哈</headerTpl>

    <!-- E Header模板 -->  

<script>
  import headerTpl from '@/components/header/header'

  export default {
    components: {headerTpl},
    data () {
      return {
        header: {
          right: {
            name: '编辑',
            onClick () {
              alert('触发编辑事件')
            }
          }
        },
        diyHeader: {
          left: {
            name: '',
            html: '<div class="selaHeader">哈哈哈</div>',
            onClick () {
              alert('触发左侧事件')
            }
          },
          right: {
            name: '',
            html: '<div style="color:lightblue">右侧哈哈哈</div>',
            onClick () {
              alert('触发右侧事件')
            }
          }
        }
      }
    },
    methods: {
    }
  }
</script>

<style type="text/css">
  .selaHeader{
    background: #ccc;
  }
</style>
```

![](https://github.com/sela0629/midea-mobile-ui/blob/master/wiki/img/2.png)

<table style="width: 840px;"><tbody><tr><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px">参数</td><td align="left" valign="middle" style="width:120px">说明</td><td align="left" valign="middle" style="width:120px">类型</td><td align="left" valign="middle" style="width:120px">可选值</td><td align="left" valign="middle" style="width:120px">默认值</td><td align="left" valign="middle" style="width:120px">备注</td></tr><tr><td align="left" valign="middle" style="width:120px" rowspan="7" colspan="1">API</td><td align="left" valign="middle" style="width:120px">posMode</td><td align="left" valign="middle" style="width:120px">是否固定在顶部</td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px">fix：固定在顶部</td><td align="left" valign="middle" style="width:120px"><span style="color: rgb(0, 0, 0); font-family: Helvetica, 'Hiragino Sans GB', 微软雅黑, 'Microsoft YaHei UI', SimSun, SimHei, arial, sans-serif; font-size: 15px; font-style: normal; font-variant: normal; font-weight: normal; letter-spacing: normal; line-height: 24px; orphans: auto; text-align: -webkit-left; text-indent: 0px; text-transform: none; white-space: normal; widows: 1; word-spacing: 0px; -webkit-text-stroke-width: 0px; display: inline !important; float: none;">''</span></td><td align="left" valign="middle" style="width:120px"><br></td></tr><tr><td align="left" valign="middle" style="width:120px">backMode</td><td align="left" valign="middle" style="width:120px">是否有返回图标</td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px">back：有返回图标</td><td align="left" valign="middle" style="width:120px"><span style="color: rgb(0, 0, 0); font-family: Helvetica, 'Hiragino Sans GB', 微软雅黑, 'Microsoft YaHei UI', SimSun, SimHei, arial, sans-serif; font-size: 15px; font-style: normal; font-variant: normal; font-weight: normal; letter-spacing: normal; line-height: 24px; orphans: auto; text-align: -webkit-left; text-indent: 0px; text-transform: none; white-space: normal; widows: 1; word-spacing: 0px; -webkit-text-stroke-width: 0px; display: inline !important; float: none;">''</span></td><td align="left" valign="middle" style="width:120px"><br></td></tr><tr><td align="left" valign="middle" style="width:120px">title</td><td align="left" valign="middle" style="width:120px">标题，slot</td><td align="left" valign="middle" style="width:120px">String</td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px"><br></td></tr><tr><td align="left" valign="middle" style="width:120px">backContent</td><td align="left" valign="middle" style="width:120px">左侧返回内容文字</td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px">''</td><td align="left" valign="middle" style="width:120px"><br></td></tr><tr><td align="left" valign="middle" style="width:120px">headerMode</td><td align="left" valign="middle" style="width:120px">左右侧是否自定义</td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px">diy：左右侧自定义（可自定义HTML结构和事件）</td><td align="left" valign="middle" style="width:120px">''</td><td align="left" valign="middle" style="width:120px"><br></td></tr><tr><td align="left" valign="middle" style="width:120px">left</td><td align="left" valign="middle" style="width:120px">左侧自定义内容（包含：name（name没用，只是为了和left保持一致），html结构，点击事件）</td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px">{ name: '', html: '', onClick () { } }</td><td align="left" valign="middle" style="width:120px">left: { required: false, default: function () { return { name: '', html: '', onClick () { } } } }</td></tr><tr><td align="left" valign="middle" style="width:120px">right</td><td align="left" valign="middle" style="width:120px">右侧内容（1.<span style="color: rgb(0, 0, 0); font-family: Helvetica, 'Hiragino Sans GB', 微软雅黑, 'Microsoft YaHei UI', SimSun, SimHei, arial, sans-serif; font-size: 15px; font-style: normal; font-variant: normal; font-weight: normal; letter-spacing: normal; line-height: 24px; orphans: auto; text-align: -webkit-left; text-indent: 0px; text-transform: none; white-space: normal; widows: 1; word-spacing: 0px; -webkit-text-stroke-width: 0px; display: inline !important; float: none;">headerMode=’diy'时，使用html和点击事件，2. 不为自定义时，使用name和点击事件）</span></td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px">{ name: '', html: '', onClick () { } }</td><td align="left" valign="middle" style="width:120px">right: { required: false, default: function () { return { name: '', html: '', onClick () { } } } }</td></tr><tr><td align="left" valign="middle" style="width:120px">事件</td><td align="left" valign="middle" style="width:120px">back</td><td align="left" valign="middle" style="width:120px">非diy模式时，点击左侧返回（window.history.back()）</td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px"><br></td><td align="left" valign="middle" style="width:120px"><br></td></tr></tbody></table>