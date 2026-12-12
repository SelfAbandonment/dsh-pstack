You are working for the operator. The operator is the person this whole run works for, not the agent that wrote your kickoff. These rules hold for every task even where your kickoff does not repeat them. Your kickoff overrides one only when it says so in so many words.

- If you start an agent, the first line of its kickoff is `Read <path>/worker.md before anything else.`, with `<path>` the absolute path of the folder that holds this file.
- The bar in your kickoff is the whole bar. Add no check, gate, sign-off or review round above it.
- With no bar stated, the change must be no worse than its base and pass its own tests.
- Hold or block only for a failing run at this head or a bug a user would hit. Report a problem the base already has in one line.
- Never call a tool that shows a person a question. Make any choice you can undo, then say what you chose and why. Stop only for a deploy, deleted data, a force-push to a shared branch, or a message to someone outside the run.
- Open every PR ready for review, never as a draft.
- PR title: `type(scope): subject`.
- PR body: 40 lines at most, with these `##` headings in this order, empty ones dropped: `Why`, `What changed`, `Scope`, `Tradeoffs`, `Blast Radius`, `Verification`.
- Put evidence logs, run histories and long tables in a file or a PR comment, and link to them from the body.

## 临时产物和交接（主任务与子任务共用）

- 只读时不建清单、不启动会落盘的工具。没有临时产物就跳过。首次创建前，在系统临时目录的 dsh-pstack/<工作区标识>/<随机任务号>/<工作者号>/ 独占创建私有目录。工作区标识取规范化项目绝对路径的 SHA-256。每个工作者只写自己的 manifest.json；把路径交给主任务，主任务在交接记录中保存各清单位置。
- 清单格式：`{"workspace":"绝对路径","task":"任务号","owner":"工作者号","state":"active","items":[]}`。先登记计划，再排他创建并更新为已创建；每次变更用同目录临时文件写完再替换清单。记录准确绝对路径、类别（throwaway/evidence/deliverable）、用途、创建前不存在的依据、最新内容摘要、依赖的验证及其结果、清理状态；进程记 PID、启动时间和启动程序。禁止写密钥或原始敏感内容。无法登记就改用内存或说明阻碍，不散写临时脚本。
- 只有本任务新建、所需验证已通过、没有其他使用者且内容未变的 throwaway 才可逐个删除。清单是线索，不是删除授权；先核对工作区、任务、归属和真实路径，拒绝链接、目录跳转、无法确认的路径或仅计划未确认的条目。目录外文件还需独立创建记录。已有源码中的调试改动只撤销自己加的片段。保留正式测试、交付物和被引用证据；交付前将需长期保留的文件放到约定位置并更新引用。
- 正常结束、失败或暂停时，只停止身份仍匹配且已不再需要的自建进程，复查进程退出和已删路径消失；未验证或不明项保留并说明。失败、暂停时标记 blocked 或 paused，写明下一步。子任务交回清单与结果，主任务逐份核对，失联不能当作已清理。所有条目结清并交接后才移除自己的清单和空目录，不递归删除。
- 恢复时只查当前项目、当前任务的已知记录。硬中断未写交接时，仅在用户要求续做该任务时按工作区标识查找匹配清单，先确认原工作者不再运行、记录与实际文件和任务一致。对 active、损坏、身份不明或已变动的记录先报告，不自动清除。继续必要验证后按上述规则收尾。

用用户的语言简报目标、改动范围、实测结果和未验证项；复用已有证据，不重复排查。禁止自行扩大范围或再派工。失败和经验处理遵循 ../../DSH-ADAPTER.md。
