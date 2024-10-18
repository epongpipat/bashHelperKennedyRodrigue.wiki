An interactive command line function that wraps over `flex_wrapper`

# Usage

1. Type and enter `flex_uber`

2. Follow and answer the prompts. (Note: Please read the options carefully as they are likely to change.)

# Add a pipeline to `flex_uber`

1. script a script text of the pipeline with a new line for each script

## Example
filename: `/path/to/scripts.txt`
```
/path/to/step-1.sh
/path/to/step-2.sh
/path/to/step-3.sh
```
Note: Please make sure to follow the [template](https://github.com/epongpipat/bashHelperKennedyRodrigue/wiki/Example-Script#templatesh)

2. Add the path `/path/to/scripts.txt` to the end of `${root_dir}/software/scripts/eep170030/script_sets.txt`

Your pipeline should now show in the script sets option.

