# Basic Repository Template

## Overview

```bash
cat >> ~/.bashrc <<'EOF'
_dotnet_bash_complete()
{
    local word="${COMP_WORDS[COMP_CWORD]}"
    COMPREPLY=( $(dotnet complete --position "${COMP_POINT}" "${COMP_LINE}" 2>/dev/null) )
}
complete -f -F _dotnet_bash_complete dotnet
EOF

source ~/.bashrc
```
