Mục tiêu: làm Claude Code trên máy này trông giống Kiro CLI V3, và để lệnh `kiro-cli claude` mở Claude Code.

Phạm vi: chỉ tạo hoặc sửa các file nêu dưới đây. Dùng nguyên văn nội dung các khối code, giữ đúng từng khoảng trắng và ký tự braille; không vẽ lại con ma.

Trước khi sửa:
- Kiểm tra `claude --version`. Bản đã thử là 2.1.358 trên macOS + zsh. Nếu bản cũ hơn không hỗ trợ mod (`claude plugin validate` báo lỗi), dừng lại và báo tôi.
- Sao lưu `~/.claude/settings.json` và file cấu hình shell nếu đã có. Không in API key hay token trong đó ra màn hình.

Việc cần làm:
1. Tạo 3 file mod và 1 file theme ở phần "Nội dung file".
2. Trong `~/.claude/settings.json`, giữ mọi thiết lập đang có và chỉ:
   - thêm đường dẫn tuyệt đối của `~/.claude/mods/kiro-banner` vào cuối `env.CLAUDE_CODE_PLUGIN_DIRS` (nối bằng `:`, trên Windows là `;`; chưa có thì tạo; có rồi thì không thêm lần nữa);
   - đặt `"theme": "custom:kiro"`.
3. Thêm hàm này vào `~/.zshrc` (hoặc `~/.bashrc` nếu dùng bash; PowerShell thì viết hàm tương đương trong `$PROFILE`), nếu chưa có:

```sh
# `kiro-cli claude [args]` runs Claude Code; anything else goes to the real kiro-cli
kiro-cli() {
  if [[ "$1" == claude ]]; then shift; claude "$@"; else command kiro-cli "$@"; fi
}
```

Ràng buộc: không sửa file chạy của Claude Code, không cài thêm gói, không ẩn dòng chế độ quyền ("auto mode on"...).

Xong khi:
- `claude plugin validate ~/.claude/mods/kiro-banner` báo passed (cảnh báo về author, README, LICENSE, icon bỏ qua được);
- `settings.json` vẫn là JSON hợp lệ và chỉ khác bản sao lưu ở hai khóa trên;
- `kiro-cli claude --version` trong shell mới in ra phiên bản Claude Code.
Cuối cùng, nhắc tôi mở phiên mới để xem, và nêu cách hoàn tác.

## Nội dung file

`~/.claude/mods/kiro-banner/.claude-plugin/plugin.json`

```json
{ "name": "kiro-banner", "version": "0.1.0", "description": "Draws a KIRO banner in place of the Claude Code welcome logo" }
```

`~/.claude/mods/kiro-banner/hooks/hooks.json`

```json
{ "modules": ["./register.tsx"] }
```

`~/.claude/mods/kiro-banner/hooks/register.tsx`

```tsx
import type { Register } from 'claude-code'

// The Kiro CLI V3 ghost, traced dot by dot: each row's braille, then one colour per character.
const GHOST = [
  ['    ⣀⣤⣤⣶⣶⣤⣤⣄⡀   ', '------ ------ ------ ------ f5efff f1ebfb f0e9fb eae4f5 e4dcef eee5f8 e8e1f3 d8cfe2 d0c8dd ------ ------ ------'],
  ['  ⢠⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣶⣄ ', '------ ------ f0eafb ede7f8 e2dbef e0d9eb e0d8eb e0d9ed ded6e9 e1daed e1daee dfd8eb e0d7ea d0c8dd a79db6 ------'],
  ['  ⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡄', '------ ------ eae3f6 e6def0 e3dcef dfd7ea e3dcef dfd7ea e0d9eb ded6e9 dfd8eb dfd7e9 ded6e8 dfd8eb cdc4d8 aaa0b9'],
  [' ⢸⣿⣿⣿⣿⣿⣿⠁⢹⣿⠁⢹⣿⣿⣧', '------ d9d2e6 e4dcef e0d9eb dfd7e9 e0d9eb e0d7ea dfd8ea e6dff1 dfd8ea dcd3e7 e0d9ed d9d2e6 d8d0e3 d2cade aba1b9'],
  [' ⢸⣿⣿⣿⣿⣿⣿⣄⣼⣿⣄⣼⣿⣿⣿', '------ e9e3f5 e0d7ea ddd3e8 e1d9ed e1daed e0d8eb e0d8eb dcd3e7 ddd4e8 dcd3e7 d7cee1 d8cfe2 d8d1e5 d6cde1 b9b0c7'],
  [' ⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿', '------ e0d9eb e0d7ea e2dbef e1daed dcd3e7 dcd3e7 dad3e7 dad3e7 dad2e6 d9d2e6 d8d1e5 d8d0e3 d9d1e5 d8d1e5 b9afc6'],
  ['⢰⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿', 'e1d9ed e4dcef ded4e8 ddd4e8 d7cee1 d8d0e3 d8d0e3 d9d1e5 d8d1e5 d8d0e3 d7d0e4 d5cce1 d8cfe2 d7cee1 d1c9dd 9084a1'],
  ['⢿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠃', 'cec5d9 c8c0d5 c1b8ce ddd3e8 dad2e6 d9d2e6 dad2e6 ddd4e8 d8d1e5 d7cfe2 d7cee1 d6cce0 d4cadf d2cadf b4a9c2 78698a'],
  ['  ⠸⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡿⠁ ', '------ ------ c4bbd0 dad2e6 d7cee1 d8cfe2 d8cfe2 ccc3d9 c1b8ce cfc6d9 d4cadf d5cbe0 ccc3d8 998da9 8a7e9a ------'],
  ['   ⠙⠛⠛⠛⠋⠁⠙⠛⠛⠉   ', '------ ------ ------ b8aec6 c2b8cf b5aac3 9489a4 807190 6f6283 b7adc5 b9b0c7 a198b2 7d6e8f ------ ------ ------'],
] as const
const PURPLE = '#c19aff'
const GRAY = '#808080'
const GREEN = '#00d787'

export const register: Register = on => {
  on('ui.render', { component: 'Welcome' }, ($, e) => {
    const { Box, Text } = $.ui.resolve(e)

    const rows = GHOST.map(([dots, colors]) => {
      const shades = colors.split(' ')

      return (
        <Text>
          {[...dots].map((dot, x) => (dot === ' ' ? ' ' : <Text color={`#${shades[x]}`}>{dot}</Text>))}
        </Text>
      )
    })

    return (
      <Box flexDirection="row" alignItems="center" gap={4} paddingLeft={2}>
        <Box flexDirection="column" flexShrink={0}>{rows}</Box>
        <Box flexDirection="column">
          <Text bold wrap="truncate">Welcome to <Text color={PURPLE}>Kiro CLI V3</Text></Text>
          <Text color={GRAY} wrap="truncate">Learn more: <Text color={PURPLE}>https://kiro.dev/docs/cli/v3/</Text></Text>
          <Text> </Text>
          <Text wrap="truncate"><Text color={PURPLE}>kiro-cli --v2</Text>   Launch the previous experience instead</Text>
        </Box>
      </Box>
    )
  })

  on('ui.render', { component: 'Placeholder' }, ($, e, next) =>
    next({ ...e, props: { ...e.props, text: 'ask a question or describe a task ↵' } }),
  )

  // Kiro's agent · model · context line, with this session's own values.
  on('ui.render', { component: 'AbovePrompt' }, async ($, e, next) => {
    if (e.props.hasSurvey) return next(e)
    const [model, usage, cwd] = await Promise.all([$.session.model(), $.session.usage(), $.session.cwd()])
    const percent = usage.context.percent ?? 0
    const { Box, Text } = $.ui.resolve(e)

    return (
      <Box flexDirection="row" justifyContent="space-between" gap={2} width={e.props.bodyColumns}>
        <Box flexShrink={0}>
          <Text>
            <Text color={PURPLE}>Default</Text>
            <Text color={GRAY}> · </Text>
            {model.replace(/^claude-/, '')}
            <Text color={GRAY}> · </Text>
            <Text color={GREEN}>{'○◔◑◕●'[Math.ceil(percent / 25)]} {percent}%</Text>
          </Text>
        </Box>
        <Text color={PURPLE} wrap="truncate-start">{cwd.split('/').pop() || cwd}</Text>
      </Box>
    )
  })

  // Hides Ponytail's `Review Audit Board Details` row; the plugin itself keeps working.
  on('ui.render', { component: 'AbovePromptList' }, ($, e, next) =>
    next({ ...e, props: { ...e.props, rows: e.props.rows.filter(row => row.plugin !== 'ponytail') } }),
  )
}
```

`~/.claude/themes/kiro.json`

```json
{
  "name": "Kiro",
  "base": "dark",
  "overrides": {
    "claude": "#c19aff",
    "claudeShimmer": "#dcc6ff",
    "promptBorder": "#4a4458",
    "promptBorderShimmer": "#746399",
    "rate_limit_fill": "#c19aff",
    "briefLabelClaude": "#c19aff",
    "permission": "#c19aff",
    "permissionShimmer": "#dcc6ff",
    "suggestion": "#c19aff",
    "planMode": "#8abeb7",
    "ide": "#70c0b1",
    "remember": "#f0c674",
    "warning": "#f0c674",
    "warningShimmer": "#f5daa5",
    "autoAccept": "#f0c674",
    "briefLabelYou": "#f0c674",
    "success": "#b5bd69",
    "error": "#cc6666",
    "merged": "#b294bb",
    "bashBorder": "#c397d8",
    "text": "#ffffff",
    "inverseText": "#282c34",
    "inactive": "#808080",
    "inactiveShimmer": "#a0a0a0",
    "subtle": "#73767b",
    "diffAdded": "#3d423c",
    "diffRemoved": "#41353b",
    "diffAddedDimmed": "#333838",
    "diffRemovedDimmed": "#353138",
    "diffAddedWord": "#555a45",
    "diffRemovedWord": "#5c3f44",
    "userMessageBackground": "#353940",
    "userMessageBackgroundHover": "#3e4148",
    "bashMessageBackgroundColor": "#353940",
    "memoryBackgroundColor": "#353940",
    "rate_limit_empty": "#53565d",
    "selectionBg": "#5a7898"
  }
}
```
