core 层已支持且已处理“重定向太多次”，但 Automated 场景层(pause/dataset 所在层)对此完全无感知。分三层说：

  1. core(Request/RequestOptions)——已有，已处理超限

  - Request.php:145-146:CURLOPT_FOLLOWLOCATION => true + CURLOPT_MAXREDIRS => $this->options->maxRedirects();
  - 默认最多 10 次，RequestOptions::withMaxRedirects()(design/11 §默认值表 + §withMaxRedirects)可调，0 表示不跟随；负数抛 InvalidArgumentException;
  - 超限行为交给 cURL:CURLOPT_MAXREDIRS 超限后 cURL 返回错误(CURLE_TOO_MANY_REDIRECTS,errno 47),经 send() 统一转为 RequestException——这正是既有的“传输异常 →
  失败”通道，不需要自行数跳；
  - 已有集成测试钉住:tests/Integration/HttpbinTest.php:71-76(httpbin.org/redirect/3,redirect_count > 0)。

  2. design/11(客户端设计)——已覆盖

  §默认值表(MAXREDIRS=10 可经 options 覆盖)、§API(withMaxRedirects)、§集成测试清单(“重定向计数”)三处都有，无缺口。

  3. design/16(执行器/场景层)——有缺口，也是你要不要补的决策点

  场景 Schema(design/14)的 settings/step 里没有暴露 redirect 相关字段：使用者没法在场景 JSON 里写“这个步骤不跟随重定向”或“最多 3 跳”。当前场景请求全部吃 core 默认(跟随 + 10 次)。

  对自动化测试的实害：测试登录接口时，302 的 Location 常是业务信号(如未授权跳转)，FOLLOWLOCATION 会把 3xx 吞掉直接给你最终 200,断言 status: 302 就永远写不出来；另外跨域重定向 +
  Cookie 自动跟随可能掩盖“cookie 丢失导致跳登录页”这类 bug。

  建议补法(design/16 + 14 各加一小节，实现量很小)：

  // 场景级 settings(默认值,步骤可覆盖)
  "redirect": { "follow": true, "max": 10 }

  - Schema:settings.redirect.follow|max + 步骤级 redirect 覆盖(校验:follow bool,max int ≥0);
  - Runner runHttpStep 的 RequestOptions 组装处追加一行分支:follow=false → withMaxRedirects(0),max → withMaxRedirects(n);
  - 断言增强随之可用:status: 302 / header: location 可直接断言(引擎无需额外处理，cURL 不跟随时 Response 自然是 3xx);
  - 错误路径零新码：超限走既有 RequestException → 步骤 failed;
  - 测试:FakeRequestFactory 捕获 maxRedirects 即可单测；真行为已有 httpbin 集成测试兜底。