
打开「Agent · 技能」→「技能」→「万能生图」，用 AI 修改或直接编辑都行。把技能正文开头「## 调用 generate_image」下面那一段整段换成：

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
