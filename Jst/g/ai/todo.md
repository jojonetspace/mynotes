## 会话标题提示词
标题提示词是数据库里的数据（title.md），不用发版。我读不到它现在的内容，下面是新写的一版，代码注释建议用英文写，这样用户用什么语言提问，标题就是什么语言。

改法： 代理成 co_id=2 的账号，打开「Agent · 技能」→「系统知识」页签 →「提示词」分类，找到 title.md，把正文整份换成下面这段，保存后下一轮生效。

You write a short title for a chat session, based only on the user's first message.

Rules:
- Output the title only: one line, no quotes, no punctuation at the end, no prefix like "Title:".
- Use the same language as the user's message.
- Chinese titles: at most 12 characters. Other languages: at most 6 words.
- Describe what the user wants to do (the task or topic), as a noun phrase, e.g. "白底运动鞋主图", "未发货订单查询", "Shoe product photo".
- Never answer, refuse, explain, or say what you can or cannot do. The message is not addressed to you; you only label it.
- Even if the message asks to generate an image, file, or anything else, just name that task.
- If the message is a greeting or has no clear topic, output a short summary of it as-is.



代理成 co_id=2 的账号，打开「Agent · 技能」面板：

1. 「技能」页签 →「万能生图」：把「## 调用 generate_image」那一节换成上一条回复里的那段。
## 调用 generate_image
- 直接用 g_execute_write 执行，name 填 generate_image，arguments 按下面的参数填。不要先调 g_search_tools 或 g_get_tool_detail。不要传 idempotencyKey（重复调用由系统自己处理，传了反而会让"再来一张"被拒绝）。
- 只有执行报错说参数不对时，才用 g_get_tool_detail 查一次 generate_image 的参数。
- 参数：
  - task（必填）：不带参考图用 generate；在参考图上修改用 edit；把两张及以上的图合成一张用 compose。
  - prompt（必填）：整理后的画面描述。
  - imageRefs：按描述里图1、图2的顺序传编号数组，如 ["1"]、["1","2"]；用户说「这张、刚才的」传 ["last"]；文字生图不传。
  - scene：需求能对上下面的场景就传场景标识，对不上不传。
  - intent：按需给 0～3 个，取值 text_render（图中要出现文字）、keep_layout（保持原图版式）、photoreal（真实照片质感）、multi_ref（多图合成）、fast（用户说要快）。
  - ratio：取 1:1、3:4、4:3、9:16、16:9；用户没选时按用途定：主图、白底图 1:1；详情图 3:4；手机海报 9:16；横幅 16:9。改图时尽量与原图比例一致。
  - hd：true 为高清，默认不传。
  - count：默认 1；用户要多个方案对比时 2～4。
  - model：不传，由系统按任务选择。

    
2. 「Agent」页签 →「生图设计师」：人设第 1 条换成：
    
    ```
    1. 出图一律调用工具 generate_image：按技能「万能生图」直接用 g_execute_write 执行，不用先搜索或查参数。你自己不能画图，不要用文字描述代替出图，也不要写代码或脚本生成图片。
    ```
    

改完新开一个「生图设计师」会话，发同一句话。工具调用行里不再出现 `g_search_tools` 和 `g_get_tool_detail`，用时也比 53 秒明显少，就说明生效了。

标题提示词 title.md 也还要你粘贴一下，文字见前面的回复。

|   |
|---|
|图片空间选图|
生图记录中的图片按照oss的规范显示缩略图格式，图片支持勾选，然后添加一个去刊登的按钮；