# Neovim

Carlos's Neovim tricks, as they land. This page starts with one:
the Antigravity `#?` hook. More tricks will be added here later.

See also [[Workflow]] for how Carlos, Antigravity, and Fluffy
work together, and [[agy]] for the Antigravity CLI itself.

## The `#?` hook: ask Antigravity from a comment

Write a question or an instruction as a `#?` comment in a file,
save the file, and the comment is dispatched to Antigravity. The
answer, or the edit, comes back through Antigravity's own pane
rather than being inserted into the buffer.

Two uses, same mechanism:

- Asking while reading: `#? Questions about this method...`
  Antigravity answers in its pane.
- Requesting an edit: `#? Change the method to do something`
  Antigravity edits the file on disk.

The hook lives in `init.lua`, added by Antigravity:

```lua
-- ## Antigravity Magic Comment Hook (#?)
-- On save, if a file contains `#? <question>`, dispatch it to Antigravity CLI.
local agy_group = vim.api.nvim_create_augroup('AntigravityHook', { clear = true })
local agy_last_sent = {}

vim.api.nvim_create_autocmd('BufWritePost', {
  group = agy_group,
  callback = function(ev)
    local lines = vim.api.nvim_buf_get_lines(ev.buf, 0, -1, false)
    local queries = {}

    for idx, line in ipairs(lines) do
      local q = line:match('^%s*#%?%s*(.+)$')
      if q then
        table.insert(queries, string.format('line %d: #? %s', idx, q))
      end
    end

    if #queries == 0 then
      agy_last_sent[ev.buf] = nil
      return
    end

    local filepath = vim.fn.fnamemodify(ev.file, ':.')
    local prompt = string.format('In %s: %s', filepath, table.concat(queries, '; '))

    -- Avoid repeating identical prompts on repeated saves
    if agy_last_sent[ev.buf] == prompt then
      return
    end
    agy_last_sent[ev.buf] = prompt

    -- If running inside tmux, find the pane running `agy` and send keys
    if vim.env.TMUX then
      local find_pane = [[
        agy_tty=$(ps -o tty= -p $(pgrep -x agy | head -n1) 2>/dev/null | tr -d ' ')
        if [ -n "$agy_tty" ]; then
          tmux list-panes -a -F '#{pane_id} #{pane_tty}' 2>/dev/null | grep "$agy_tty" | cut -d' ' -f1
        fi
      ]]
      local pane = vim.fn.system(find_pane):gsub('%s+', '')
      if pane ~= '' then
        vim.fn.system({ 'tmux', 'send-keys', '-t', pane, prompt, 'Enter' })
        vim.notify('[Antigravity] Sent prompt from ' .. filepath, vim.log.levels.INFO)
        return
      end
    end

    -- Fallback: invoke agy non-interactively if not running in tmux
    vim.fn.jobstart({ 'agy', '-c', '-p', prompt }, {
      on_stdout = function(_, data)
        if data and #data > 0 and data[1] ~= '' then
          vim.notify('[Antigravity] ' .. table.concat(data, '\n'), vim.log.levels.INFO)
        end
      end,
    })
  end,
})
```

## How it works

### 1. It runs on every save

The hook is a `BufWritePost` autocmd in its own augroup,
`AntigravityHook`, so it fires for every buffer saved in Neovim,
not for one filetype. Saving is the trigger: nothing is sent
while you are still typing the comment.

### 2. It scans for `#?` lines

Each line of the saved buffer is matched against
`^%s*#%?%s*(.+)$`. That means:

- The `#?` must start the line, apart from leading whitespace.
  A trailing comment after code, such as `x = 1  #? ...`,
  does not match.
- The `#` must be followed by a literal `?`, then some text.
  A plain `#` comment, or a bare `#?` with nothing after it,
  does not match.
- It is a `#` comment, so it works in Ruby, Python, shell, and
  the like, but not in Lua files, where comments start with
  `--`. The hook will not trigger inside `init.lua` itself.

Every matching line is kept, with its line number. Several
`#?` lines in one file are batched into a single prompt,
joined with `; `, for example:

```
In lib/wile/foo.rb: line 12: #? Questions about this method...; line 30: #? Change the method to do something
```

The path is relative to Neovim's current directory
(`fnamemodify(ev.file, ':.')`), so Antigravity gets a path it
can open, not an absolute path.

### 3. It does not resend an unchanged prompt

The prompt for each buffer is remembered in `agy_last_sent`.
Saving again without changing any `#?` line sends nothing, so
repeated saves do not spam Antigravity's pane. Saving with no
`#?` lines left clears the memory, so deleting a question and
re-adding the same wording later will send it again.

### 4. Delivery: the tmux pane first, a fresh `agy` as fallback

If Neovim is running inside tmux, the hook looks for the pane
running `agy`: it takes the first process named `agy`
(`pgrep -x agy`), finds that process's tty with `ps`, and maps
the tty to a pane id via `tmux list-panes -a`. In Carlos's
session that is pane 10, where `agy -c` runs (see
[[Workflow]]). It then sends the prompt to that pane with
`tmux send-keys`, followed by `Enter`, and notifies
`[Antigravity] Sent prompt from <path>`.

If there is no tmux session, or no pane running `agy` is
found, it falls back to starting Antigravity non-interactively
with `agy -c -p <prompt>` and notifying with whatever that
command prints. Either way, the answer is not inserted into
the buffer.

### 5. What Antigravity receives, and what it does not

The prompt contains only the file path, the line numbers, and
the `#?` texts. It does not contain the file contents, and it
does not contain the surrounding code. Antigravity has to open
the file itself and read around the given lines to find the
method the question is about. That is also why the wording of
the `#?` line decides the mode: a question gets an answer in
Antigravity's pane, an instruction gets an edit to the file
on disk.

### 6. Getting the edit back into Neovim

Neovim's `autoread` option is on by default, so a buffer that
has no unsaved changes of its own is reloaded automatically
once Neovim next checks the file's timestamp, for example when
switching back to the Neovim pane. That is what makes the edit
mode feel seamless: Antigravity edits the file, and the buffer
picks the edit up.

The one case it does not cover is a buffer with unsaved
changes in Neovim itself. Then `autoread` will not silently
reload over those changes, and saving that buffer afterwards
would overwrite Antigravity's edit.
