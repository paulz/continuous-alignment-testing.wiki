## Pro Tips
from [@WeDoTDD](https://github.com/WeDoTDD) wiki, see [PyCharm Setup](https://github.com/WeDoTDD/continuous-alignment-testing/wiki/PyCharm-Setup/_compare/49953260da3c54235217eadbbd26a5e62de0d6d4?short_path=8aa7e62#diff-8aa7e62db2cf9d259e606d4492db4aa1a0269e612efc8635d61860e14ed7516d):

### Plugins
Recommended plugins: 
|Name|Link|Reason|
|---|---|---|
|RyeCharm|https://plugins.jetbrains.com/plugin/25230-ryecharm|uv package manager support|

### Working with UV
```bash
# Initialize dependencies
uv sync

# Run tests
uv run pytest

# Add packages
uv add cat-ai