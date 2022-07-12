### Task Class Hierarchy

* Task ([task.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/task.py))
    * SimpleTask ([task.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/task.py))
        * SetItemKey ([task.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/task.py))
        * PrintItem ([task.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/task.py))
        * PrepareStatsForTracker ([tracker.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/tracker.py))
    * LimitConcurrent ([task.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/task.py))
    * ConditionalTask ([task.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/task.py))
    * ExternalProcess ([externalprocess.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/externalprocess.py))
        * WgetDownload ([externalprocess.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/externalprocess.py))
        * RsyncUpload ([externalprocess.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/externalprocess.py))
        * CurlUpload ([externalprocess.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/externalprocess.py))
    * TrackerRequest ([tracker.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/tracker.py))
        * GetItemFromTracker ([tracker.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/tracker.py))  
          Example:
          ```
              GetItemFromTracker(f'http://{TRACKER_HOST}/{TRACKER_ID}', downloader, VERSION),
          ```
          where TRACKER_HOST is the hostname of the tracker (e.g. `tracker.archiveteam.org`), TRACKER_ID is the tracker project (e.g. `glencoe`), and VERSION is the pipeline version (update it whenever you make a non-cosmetic change to make administration easier!). **Don't define `downloader` yourself; it'll automatically get populated by Seesaw.**
        * SendDoneToTracker ([tracker.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/tracker.py))
        * UploadWithTracker ([tracker.py](https://github.com/ArchiveTeam/seesaw-kit/blob/master/seesaw/tracker.py))

TODO: Description how to use the different tasks.