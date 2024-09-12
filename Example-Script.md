# template.sh

```
#!/bin/bash

# ------------------------------------------------------------------------------
# parallel engine settings
# ------------------------------------------------------------------------------
# insert sge/slurm settings here

# ------------------------------------------------------------------------------
# modules
# ------------------------------------------------------------------------------
module load bashHelperKennedyRodrigue
source bashHelperKennedyRodrigueFunctions.sh
# insert additional modules here

# ------------------------------------------------------------------------------
# args/hdr
# ------------------------------------------------------------------------------
parse_args "$@"
req_args=(study sub ses) # can be edited
check_req_args ${req_args[@]}
print_header
set -e

# ------------------------------------------------------------------------------
# paths
# ------------------------------------------------------------------------------
root_dir=`get_root_dir kenrod`

# insert/modify paths here
declare -A in_paths
in_paths[file1]="${root_dir}/study-${study}/sub-${sub}/ses-${ses}/file1"
in_paths[file2]="${root_dir}/study-${study}/sub-${sub}/ses-${ses}/file2"

declare -A out_paths
out_paths[file1]="${root_dir}/study-${study}/sub-${sub}/ses-${ses}/output_file1"
out_paths[file2]="${root_dir}/study-${study}/sub-${sub}/ses-${ses}/output_file2"

# ------------------------------------------------------------------------------
# check paths
# ------------------------------------------------------------------------------
check_in_paths ${in_paths[@]}

# ------------------------------------------------------------------------------
# main
# ------------------------------------------------------------------------------
# insert code here
# cmd="example_function -i ${in_paths[file1]} -o ${out_paths[file1]}
# eval_cmd -c "${cmd}" -o ${out_paths[file1]} --overwrite ${overwrite} --print ${print}

# ------------------------------------------------------------------------------
# end
# ------------------------------------------------------------------------------
ensure_permissions ${out_paths[@]}
print_footer
```

# usage

## via bash
```
bash template.sh --study <study> --sub <sub> --ses <ses>
```

## via SLURM
```
sbatch template.sh --study <study> --sub <sub> --ses <ses>
```