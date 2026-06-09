# Rustabaga

Rustabaga is a fast, lightweight, and minimalist music organizer written in Rust. 
It is inspired by projects like `beets` but designed specifically for setups 
where media files need to remain seeding in a torrent client.

> ⚠️ **Project is currently in the design and planning phase (WIP).**

## The Problem

Popular music managers excel at organizing music collections by renaming files 
based on metadata and moving them into clean folder structures. However, 
they don't play well with setups where the imported tracks must continue 
seeding in a torrent client. 

Most existing tools force you to either duplicate files (wasting storage space) or leave 
the original files in the chaotic torrent downloads folder while making 
symlinks into the library (which keeps the downloads directory messy).

## The Rustabaga Way

Rustabaga solves this problem elegantly by reversing the process:
1. **Clean Library:** Files are physically moved or copied into a structured 
library folder (e.g., `/Music/Artist/Album/Track.flac`) based on their metadata.
2. **Intact Torrents:** Symbolic links (symlinks) are automatically created 
back in the downloads folder using their **original** filenames.

To the torrent client, nothing changes—it continues seeding files from their 
original paths, while your actual music collection stays perfectly organized and clean.

## License

MIT / Apache-2.0
