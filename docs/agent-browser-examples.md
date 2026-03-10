# agent-browser 案例文档

## 基础操作

### 打开页面与导航
```bash
npx agent-browser open https://example.com
npx agent-browser get url              # 获取当前 URL
npx agent-browser get title            # 获取页面标题
npx agent-browser back                 # 后退
npx agent-browser forward              # 前进
npx agent-browser reload               # 刷新
```

### 页面快照与元素定位
```bash
npx agent-browser snapshot -i          # 只看可交互元素（推荐）
npx agent-browser snapshot             # 完整可访问性树
npx agent-browser snapshot -s "#main"  # 限定区域
npx agent-browser snapshot -c -d 3     # 精简输出，限制深度
```

### 点击与输入
```bash
npx agent-browser click @e1            # 通过 ref 点击
npx agent-browser fill @e2 "文本"       # 清空并填入
npx agent-browser type @e3 "文本"       # 追加输入
npx agent-browser press Enter          # 按键
npx agent-browser dblclick @e1         # 双击
npx agent-browser hover @e1            # 悬停
```

### 语义查找
```bash
npx agent-browser find role button click --name "提交"
npx agent-browser find text "登录" click
npx agent-browser find label "邮箱" fill "test@test.com"
npx agent-browser find placeholder "搜索" fill "关键词"
npx agent-browser find testid "submit-btn" click
```

### 获取内容
```bash
npx agent-browser get text @e1         # 获取文本
npx agent-browser get html @e1         # 获取 HTML
npx agent-browser get value @e1        # 获取输入框值
npx agent-browser get attr @e1 href    # 获取属性
npx agent-browser eval "document.title"  # 执行 JS
```

## 表单操作

### 下拉选择
```bash
npx agent-browser select @e1 "选项值"
```

### 复选框/单选
```bash
npx agent-browser check @e1
npx agent-browser uncheck @e1
```

### 文件上传
```bash
npx agent-browser upload @e1 "file1.pdf,file2.jpg"
```

## 等待与状态

### 等待
```bash
npx agent-browser wait 2000            # 等待毫秒
npx agent-browser wait "#result"       # 等待元素出现
npx agent-browser wait --text "成功"   # 等待文本出现
npx agent-browser wait --url "*/dash"  # 等待 URL 匹配
npx agent-browser wait --load networkidle  # 等待网络空闲
```

### 检查状态
```bash
npx agent-browser is visible @e1
npx agent-browser is enabled @e1
npx agent-browser is checked @e1
```

## 登录与会话

### 登录流程
```bash
# 1. 显示浏览器窗口让用户操作
npx agent-browser --headed open https://example.com/login

# 2. 等待用户登录完成后...

# 3. 保存登录态
npx agent-browser state save .opencode/userdata/example-auth.json

# 4. 下次直接使用保存的登录态
npx agent-browser --state .opencode/userdata/example-auth.json open https://example.com/dashboard
```

### Cookies 与存储
```bash
npx agent-browser cookies              # 获取所有 cookies
npx agent-browser cookies set name value
npx agent-browser cookies clear

npx agent-browser storage local        # 获取 localStorage
npx agent-browser storage local set key value
```

## 截图与导出

### 截图
```bash
npx agent-browser screenshot           # 保存到临时目录
npx agent-browser screenshot page.png  # 指定路径
npx agent-browser screenshot --full    # 全页面截图
npx agent-browser screenshot --annotate  # 带元素标注
```

### PDF
```bash
npx agent-browser pdf page.pdf
```

## 多标签页

```bash
npx agent-browser tab                  # 列出标签页
npx agent-browser tab new              # 新建标签
npx agent-browser tab new https://example.com
npx agent-browser tab 2                # 切换到第 2 个
npx agent-browser tab close            # 关闭当前
npx agent-browser tab close 2          # 关闭第 2 个
```

## iframe

```bash
npx agent-browser frame "#iframe-id"   # 进入 iframe
npx agent-browser frame main           # 返回主框架
```

### iframe 内操作
```bash
# 进入 iframe
npx agent-browser frame "#editor-iframe"

# 在 iframe 内操作
npx agent-browser snapshot -i
npx agent-browser fill @e1 "内容"

# 返回主框架
npx agent-browser frame main
```

## hover 后操作（下拉菜单等）

```bash
# 先 hover 触发下拉
npx agent-browser hover @menu-trigger

# 等待下拉出现
npx agent-browser wait 500

# 再点击下拉中的选项
npx agent-browser click @dropdown-item
```

## 对话框

```bash
npx agent-browser dialog accept        # 确认
npx agent-browser dialog accept "输入文本"  # 带输入
npx agent-browser dialog dismiss       # 取消
```

## 滚动

```bash
npx agent-browser scroll down 500      # 向下滚动 500px
npx agent-browser scroll up
npx agent-browser scrollintoview @e1   # 滚动到元素可见
```

## 拖拽

```bash
npx agent-browser drag @e1 @e2         # 从 e1 拖到 e2
```

## 网络操作

### 拦截请求
```bash
npx agent-browser network route "**/api/*" --body '{"code":0}'
npx agent-browser network route "**/ad/*" --abort  # 阻止请求
npx agent-browser network unroute "**/api/*"
```

### 查看请求
```bash
npx agent-browser network requests
npx agent-browser network requests --filter api
```

### 拦截 API 获取数据
```bash
# 1. 先开启请求追踪
npx agent-browser open https://example.com

# 2. 执行操作触发 API 请求
npx agent-browser click @load-more

# 3. 查看所有请求
npx agent-browser network requests

# 4. 筛选特定 API
npx agent-browser network requests --filter "/api/data"
```

### Mock API 响应
```bash
# 拦截并返回模拟数据
npx agent-browser network route "**/api/user" --body '{"name":"test","id":1}'

# 拦截并返回 JSON（需要 base64 或转义）
npx agent-browser network route "**/api/list" --body '{"items":[]}'

# 阻止某些请求（如广告、统计）
npx agent-browser network route "**/analytics/*" --abort
npx agent-browser network route "**/ad/*" --abort
```

## 调试

```bash
npx agent-browser --headed open url    # 显示浏览器
npx agent-browser --debug open url     # 详细日志
npx agent-browser console              # 查看控制台输出
npx agent-browser errors               # 查看页面错误
npx agent-browser highlight @e1        # 高亮元素
```

## 完整案例

### 案例1：搜索并获取结果
```bash
npx agent-browser open https://www.baidu.com
npx agent-browser find label "搜索" fill "agent-browser"
npx agent-browser find role button click --name "百度一下"
npx agent-browser wait --load networkidle
npx agent-browser snapshot -s "#content_left" -c
npx agent-browser screenshot result.png
npx agent-browser close
```

### 案例2：表单填写提交
```bash
npx agent-browser open https://example.com/form
npx agent-browser find label "姓名" fill "张三"
npx agent-browser find label "邮箱" fill "test@example.com"
npx agent-browser select @gender "male"
npx agent-browser check @agree
npx agent-browser find role button click --name "提交"
npx agent-browser wait --text "提交成功"
```

### 案例3：登录后抓取数据
```bash
# 首次登录
npx agent-browser --headed open https://example.com/login
# ... 用户手动登录 ...
npx agent-browser state save .opencode/userdata/example-auth.json

# 后续使用
npx agent-browser --state .opencode/userdata/example-auth.json open https://example.com/data
npx agent-browser wait "#data-table"
npx agent-browser eval "JSON.stringify([...document.querySelectorAll('tr')].map(tr => tr.textContent))"
npx agent-browser close
```

### 案例4：多页面抓取
```bash
npx agent-browser open https://example.com/list
npx agent-browser snapshot -s "#list" -c

# 点击第一条
npx agent-browser click @e1
npx agent-browser wait "#detail"
npx agent-browser get text "#content"

# 返回列表
npx agent-browser back
npx agent-browser wait "#list"

# 点击第二条
npx agent-browser click @e2
# ...
```

### 案例5：处理分页
```bash
npx agent-browser open https://example.com/items

for page in 1 2 3; do
  npx agent-browser snapshot -s "#items" -c
  # 处理当前页...
  
  # 点击下一页
  npx agent-browser click "text=下一页"
  npx agent-browser wait --load networkidle
done
```

### 案例6：iframe 内操作
```bash
npx agent-browser open https://example.com/page-with-iframe

# 进入 iframe
npx agent-browser frame "#content-frame"

# 获取 iframe 内的快照
npx agent-browser snapshot -i

# 在 iframe 内填写表单
npx agent-browser fill @e1 "内容"
npx agent-browser click @e2

# 返回主框架继续操作
npx agent-browser frame main
npx agent-browser click @submit
```

### 案例7：hover 触发下拉菜单
```bash
npx agent-browser open https://example.com

# hover 触发下拉菜单
npx agent-browser hover @menu-trigger

# 等待下拉菜单出现
npx agent-browser wait ".dropdown-menu"

# 重新获取快照（下拉内容会更新）
npx agent-browser snapshot -i

# 点击下拉选项
npx agent-browser click @dropdown-item
```

### 案例8：hover 后显示的按钮
```bash
# 某些按钮只有 hover 时才显示
npx agent-browser hover @card-item

# hover 后立即点击出现的按钮
npx agent-browser wait 300
npx agent-browser snapshot -i
npx agent-browser click @delete-btn
```

### 案例9：拦截 API 获取数据
```bash
npx agent-browser open https://example.com/dashboard

# 执行操作触发请求
npx agent-browser click @refresh-btn
npx agent-browser wait --load networkidle

# 查看捕获的 API 请求
npx agent-browser network requests --filter "/api/"

# 输出示例：
# GET /api/user/list → 200
# POST /api/data/query → 200
```

### 案例10：Mock API 测试
```bash
# 拦截登录 API，模拟成功
npx agent-browser network route "**/api/login" --body '{"code":0,"token":"fake-token"}'

# 打开页面，登录会自动"成功"
npx agent-browser open https://example.com/login
npx agent-browser fill @username "test"
npx agent-browser fill @password "test"
npx agent-browser click @login-btn

# 因为 API 被 mock，直接跳转到首页
npx agent-browser wait --url "*/home"
```
