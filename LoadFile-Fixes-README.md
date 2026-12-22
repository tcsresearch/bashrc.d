
What changed and why

• Subshell fixed: Running source "$1" directly inside the if statement loads all variables and functions into your active shell environment instead of discarding them when $(...) exits.
• ShellCheck SC2181 fixed: Testing if source "$1" ...; then directly avoids checking $? separately.
• ShellCheck SC2059 fixed: Passing $1, $GREEN, and $RED as arguments to %s and %b prevents printf from breaking if a filename ever contains a % or backslash character.
• ShellCheck SC1090 silenced: Added # shellcheck source=/dev/null right above source "$1" so ShellCheck doesn't warn about non-constant source paths.
(Note: If your goal is to terminate the entire parent script when a file fails to load—rather than just returning 1 from the function—change return 1 to exit 1 or run set -e in your main script.)
