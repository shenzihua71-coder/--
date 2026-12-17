
powershell


# TUI 里按 Tab 切到 armor（primary）
mimo

# 直接指定
mimo --agent armor \n
mimo run --agent armor "你的任务"

# 设为默认 agent
cd E:\signbox\mimocode-armor
.\install.ps1 -Scope global -SetDefault
注意 -SetDefault 会改写 ~/.config/mimocode/mimocode.jsonc 的 default_agent；不想要默认就只用 Tab 切换。
