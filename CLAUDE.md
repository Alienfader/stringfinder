# CLAUDE.md - AI Assistant Guide for StringFinder

## Project Overview

**StringFinder** is a Python utility that recursively scans directories to find files containing a target string. The project offers three versions with progressively enhanced features:

1. **Basic**: Simple string search functionality
2. **With History**: Adds input history with selection
3. **With History + Delete**: Adds readline support for enhanced terminal editing

**License**: Public Domain (Unlicense)

**Language**: Python 3
**Dependencies**: Standard library only (`os`, `readline`)

---

## Repository Structure

```
stringfinder/
├── LICENSE                                          # Unlicense (Public Domain)
├── README.md                                        # User-facing documentation
├── CLAUDE.md                                        # This file - AI assistant guide
├── stringfinder.py                                  # Base version - simple string search
├── stringfinder_with__history.py                   # Enhanced with input history
└── stringfinder_with__history_delete_function.py   # Enhanced with readline support
```

### File Purposes

| File | Lines | Purpose | Key Features |
|------|-------|---------|--------------|
| `stringfinder.py` | 39 | Base implementation | Simple directory search, UTF-8 encoding |
| `stringfinder_with__history.py` | 61 | History-enhanced version | Input history tracking and selection |
| `stringfinder_with__history_delete_function.py` | 63 | Full-featured version | Readline support, Ctrl+W word deletion |

---

## Core Functions

### `scan_files_for_string(directory, target_string)`

**Location**: All three Python files (lines 3-26)

**Purpose**: Recursively scans all files in a directory for a target string.

**Parameters**:
- `directory` (str): Absolute or relative path to search directory
- `target_string` (str): String to search for (case-sensitive, substring match)

**Returns**: List of file paths containing the target string

**Implementation Details**:
- Uses `os.walk()` for recursive directory traversal
- Opens files with UTF-8 encoding
- Performs substring matching (`target_string in file.read()`)
- Silently skips unreadable files (binary files, permission errors, encoding issues)
- Bare `except:` clause catches all exceptions (intentional for robustness)

**Error Handling Philosophy**: Fail silently on individual files, continue scanning. No error messages to user for skipped files.

### `get_input_with_history(prompt, history_list)`

**Location**:
- `stringfinder_with__history.py` (lines 28-44)
- `stringfinder_with__history_delete_function.py` (lines 27-43)

**Purpose**: Provides interactive input with history selection.

**Parameters**:
- `prompt` (str): Message to display to user
- `history_list` (list): Mutable list tracking previous inputs

**Behavior**:
1. Displays prompt and numbered history items
2. User can enter a number to select from history
3. User can enter new text (appended to history)
4. Returns selected or new input

**Side Effects**: Modifies `history_list` by appending new inputs

---

## Code Evolution & Versions

### Version Progression

1. **stringfinder.py** (Initial - commit f5c9eee)
   - Simple, straightforward implementation
   - No dependencies beyond `os`
   - Best for: Scripts, automation, minimal deployments

2. **stringfinder_with__history.py** (commit 53122c4)
   - Adds `get_input_with_history()` function
   - Maintains separate histories for directory and search string
   - Best for: Interactive repeated searches

3. **stringfinder_with__history_delete_function.py** (Latest - commit 294d52d)
   - Adds `import readline` (line 2)
   - Configures Ctrl+W for word deletion (line 46)
   - Best for: Power users, terminal-heavy workflows

### Which Version to Modify?

**General Rule**: Make changes to the **most recent version** first (`stringfinder_with__history_delete_function.py`), then backport if requested.

**Exception**: If a change is requested for a specific feature level, modify that version only.

---

## Development Conventions

### Python Style

- **Indentation**: 4 spaces (standard Python)
- **Docstrings**: Google-style with `:param` and `:return` sections
- **Encoding**: UTF-8 for all file operations
- **Line Length**: No strict limit observed (~80-100 chars typical)
- **Naming**: Snake_case for functions and variables

### Error Handling Pattern

```python
try:
    with open(file_path, 'r', encoding='utf-8') as file:
        # Process file
except:
    pass  # Silently skip - intentional for robustness
```

**Rationale**: The tool should never fail because of a single unreadable file. User expects a list of matches, not error messages about files they may not care about.

### Input/Output Conventions

- **Prompts**: Clear, action-oriented (`Enter the directory path to search in:`)
- **Output Format**:
  - Header line with search string
  - One file path per line
  - Empty result message if no matches
- **User Experience**: Interactive, synchronous, blocking I/O

---

## Common Development Tasks

### Adding a New Feature

1. **Determine Target Version**: Which file(s) need the feature?
2. **Read Existing Code**: Use `Read` tool to examine current implementation
3. **Maintain Consistency**: Follow existing patterns (docstrings, error handling)
4. **Test Manually**: Provide test commands for user to run
5. **Update README.md**: If adding user-facing features

### Refactoring Guidelines

- **Preserve Behavior**: All three versions should maintain their distinct feature sets
- **Don't Break CLI**: The `if __name__ == '__main__'` block interface is stable
- **Keep Dependencies Minimal**: Prefer standard library
- **Backward Compatibility**: Don't change function signatures without good reason

### Code Review Checklist

- [ ] UTF-8 encoding specified for file operations
- [ ] Docstrings updated if function signatures changed
- [ ] Error handling follows silent-skip pattern
- [ ] Works with both absolute and relative paths
- [ ] No external dependencies introduced (unless justified)
- [ ] Tested with: empty directory, binary files, permission errors

---

## Testing Guidelines

### Manual Testing Script

```bash
# Create test environment
mkdir -p /tmp/stringfinder_test/subdir
echo "target_string_here" > /tmp/stringfinder_test/file1.txt
echo "other content" > /tmp/stringfinder_test/file2.txt
echo "target_string_here again" > /tmp/stringfinder_test/subdir/file3.txt
dd if=/dev/urandom of=/tmp/stringfinder_test/binary.dat bs=1024 count=1

# Run test
python3 stringfinder.py
# Input: /tmp/stringfinder_test
# Input: target_string_here

# Expected output: file1.txt and subdir/file3.txt paths
# Expected behavior: Binary file silently skipped

# Cleanup
rm -rf /tmp/stringfinder_test
```

### Edge Cases to Test

1. **Empty directory**: Should report "No files found"
2. **Binary files**: Should skip without error
3. **Permission denied**: Should skip without error
4. **Symbolic links**: Should follow and process
5. **Non-existent directory**: Will error (expected behavior)
6. **Empty string search**: Will match all text files
7. **Unicode in search string**: Should work (UTF-8 encoding)

---

## Git Workflow

### Branch Strategy

- **Main Branch**: Not explicitly specified (likely `main` or `master`)
- **Feature Branches**: Use `claude/` prefix (e.g., `claude/add-feature-name`)

### Commit Message Style

Based on repository history:
- Lowercase, concise descriptions
- No conventional commit prefixes observed
- Examples: "stringfinder_with__history", "string finder", "Update README.md"

### Pushing Changes

```bash
# Always use -u flag for new branches
git push -u origin claude/branch-name

# Branch names MUST start with 'claude/' for this workflow
```

---

## Architecture Decisions

### Why Three Separate Files Instead of Feature Flags?

**Rationale**: Simplicity and clarity
- Each file is self-contained and runnable
- Users can choose the version they need without configuration
- No conditional logic cluttering the code
- Easy to understand progression of features

### Why No External Dependencies?

**Rationale**: Portability and reliability
- Works on any Python 3 installation
- No `requirements.txt` or virtual environment needed
- No dependency version conflicts
- Easy to copy and run anywhere

### Why Bare `except:` Instead of Specific Exceptions?

**Rationale**: User experience over debugging
- `UnicodeDecodeError`, `PermissionError`, `IsADirectoryError` all handled the same way
- Users don't care why a file wasn't readable
- Tool should never crash mid-scan
- **Note**: This is an intentional design choice, not lazy error handling

---

## AI Assistant Best Practices

### When Analyzing This Codebase

1. **Read Before Editing**: Always use `Read` tool to see current state
2. **Check All Versions**: A change might affect multiple files
3. **Preserve Simplicity**: Don't over-engineer solutions
4. **Test Assumptions**: The code is simple, but behavior matters

### When Making Changes

1. **Start with Latest**: Modify `stringfinder_with__history_delete_function.py` first
2. **Maintain Feature Parity**: Each version should work independently
3. **Update Documentation**: README.md is the user-facing contract
4. **Consider Backports**: Ask if changes should apply to all versions

### When Debugging Issues

1. **Reproduce First**: Create a test case that demonstrates the problem
2. **Check File System**: Many issues are path-related or permission-related
3. **Test Encoding**: UTF-8 assumption may not hold for all files
4. **Consider Context**: How is the script being used? (Interactive vs. automated)

### Communication Style

- **Be Concise**: This is a simple tool, explanations should match
- **Provide Examples**: Show usage patterns and test commands
- **Respect Simplicity**: Don't suggest complex features without clear need
- **File References**: Use format `filename:line_number` (e.g., `stringfinder.py:19`)

---

## Quick Reference

### File I/O Pattern
```python
try:
    with open(file_path, 'r', encoding='utf-8') as file:
        content = file.read()
except:
    pass
```

### Directory Traversal Pattern
```python
for foldername, subfolders, filenames in os.walk(directory):
    for filename in filenames:
        file_path = os.path.join(foldername, filename)
```

### History Selection Pattern
```python
if user_input.isdigit() and 0 < int(user_input) <= len(history_list):
    return history_list[int(user_input) - 1]
else:
    history_list.append(user_input)
    return user_input
```

---

## Frequently Asked Questions

### Q: Why not use `grep` or `ag` or `ripgrep`?

**A**: StringFinder is a learning/teaching tool and standalone utility. It demonstrates Python file I/O and directory traversal without external dependencies.

### Q: Should I add regex support?

**A**: Only if explicitly requested. The current substring matching is intentionally simple and predictable.

### Q: Should I add case-insensitive search?

**A**: Only if requested. Adding flags/options increases complexity. Consider making it a new version if needed.

### Q: Should I add file type filtering?

**A**: Only if requested. Current behavior (process all readable text files) is simple and predictable.

### Q: Should I improve the error handling to show which files were skipped?

**A**: Only if requested. The silent-skip behavior is intentional. Users typically don't care about binary files or permission errors when searching for text.

### Q: Should I consolidate the three files into one with command-line flags?

**A**: No, unless explicitly requested. The three-file structure is a deliberate design choice for simplicity and clarity.

---

## Version History

- **Initial Release** (f5c9eee): Basic string finder functionality
- **History Feature** (53122c4): Added input history with selection
- **Readline Support** (294d52d): Added Ctrl+W word deletion
- **Documentation** (current): Added this CLAUDE.md guide

---

## Contact & Contribution

**License**: Public Domain (Unlicense) - Feel free to use, modify, or distribute

**Repository**: Part of Alienfader/stringfinder

**AI Assistant Notes**: This is a learning-oriented project. Maintain simplicity and clarity when making changes. The straightforward implementation is a feature, not a limitation.

---

*Last Updated: 2025-11-17*
*For: Claude and other AI assistants working with this codebase*
