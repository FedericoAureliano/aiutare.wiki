_For reference, navigate to `aiutare/bin/TEMPLATE` to see examples of the required files_

1. Fill in `config.json` with the required information; absolute filepaths strongly recommended.
    * All files (including the config) can be located anywhere on your machine as long as proper paths are provided.

2. Each program you would like to benchmark will need its own `name_handler.py` file.
    * You are **required** to fill in the body of the `output_handler` function.
    * The `write_results` function is usable as-is but can be extended where indicated.

3. The provided `schemas.py` is usable as-is but can be extended where indicated.

4. Finally, call `./prepare.sh [absolute path to config.json file]`