| args      | aliases                         | description                                  | options          | default |
|-----------|---------------------------------|----------------------------------------------|------------------|---------|
| study     | ${study}<br>${study_uc}         | study label<br>study label (uppercase)       |                  |         |
| sub       | ${sub}                          | subject label                                |                  |         |
| ses       | ${ses}<br>${wave}               | session label (if numeric, zero-padded; if character, as is)<br>session label (integer) |                  |         |
| scan      | ${scan}                         | scan label                                   |                  |         |
| task      | ${task}                         | task label                                   |                  |         |
| run       | ${run}                          | run label                                    |                  |         |
| hemi      | ${hemi}<br>${hemisphere}<br>${Hemisphere}<br>${hemi_alt}<br>${hemi_opposite} | hemi label (L, R)<br>hemi label (left, right)<br>hemi label (Left, Right)<br>hemi label (lh, rh)<br>hemi label opposite (R, L) | L or R           |         |
| desc      | ${desc}                         | desc label                                   |                  |         |
| airc_id   | ${airc_id}<br>${airc_id_number} | airc id label<br>airc id label (number only) |                  |         |
| data_ref  | ${data_ref}                     | data reference label                         |                  |         |
| date      | ${date}                         | date label                                   | format: YYYYMMDD |         |
| overwrite | ${overwrite}                    | overwrite option                             | 0 or 1           | 0       |
| print     | ${print}                        | print option                                 | 0 or 1           | 0       |