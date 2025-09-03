## Installation

Follow instructions for installing from a [GitHub branch](https://github.com/Eelbrain/Eelbrain/wiki/Installing#a-branch-from-github), but using the BIDS branch:

    $ curl -O https://raw.githubusercontent.com/zhangwenchili/Eelbrain/refs/heads/feat-load_evoked/env-dev.yml
    $ mamba env create --file=env-dev.yml
    $ pip install https://github.com/zhangwenchili/Eelbrain/archive/feat-load_evoked.zip

For more details: https://github.com/Eelbrain/Eelbrain/wiki/Installing#a-branch-from-github


## Eelbrain entities -> BIDS entities

    subject ->  subject
    None    ->  session (a logical grouping, doesn't enforce anything)
    session ->  task
    None    ->  acquisition (used to distinguish a different set of acquisition  parameters)
    None    ->  run (used to distinguish separate data acquisitions with the same acquisition parameters and task)
    visit   ->  None

For more details: https://bids-specification.readthedocs.io/en/stable/appendices/entities


## File structure

    derivatives root                  {root}/derivatives
    ICA                                  /ica/*_ica.fif
    trans file                           /trans/*_trans.fif
    freesurfer MRI                       /freesurfer
    Eelbrain generated files             /eelbrain
    cache directory                         /cache
    preprocessed raw                           /raw/{subject_session}
    event-file                                    /*_evts.pickle
    interp-file                                   /*_interp.pickle
    fwd-file                                      /*_fwd.fif
    cov file                                      /*_cov.fif
    cov info file                                 /*_info.txt
    inv-file                                      /*_inv.fif
    evoked                                     /evoked/*_ave.fif
    test results                               /test/{group}_{analysis}/*.pickle
    epoch rejection                         /epoch selection/*_epoch.pickle
    result output files                     /results
    plot files                              /result plots

## MneExperiment changes

1. Removed attributes: [session](https://eelbrain.readthedocs.io/en/stable/experiment.html#session), [visit](https://eelbrain.readthedocs.io/en/stable/experiment.html#visit) 
2. Removed state entry `recording`
3. New attribute: ignore_entities to exclude some files, e.g. `ignore_entities = { 'ignore_runs': ('2', '3'), 'ignore_sessions': 'mri' }`