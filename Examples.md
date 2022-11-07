After you've [cloned and set up the library](https://github.com/BURG3R5/matrix-encrypted-search/wiki/Setup-for-Development), you might want to go through some examples. Inside the `examples` directory, you can find three python scripts showcasing the library's capabilities and a [README](https://github.com/BURG3R5/matrix-encrypted-search/tree/main/examples#readme) briefly describing what each script demonstrates.

This Wiki page goes into some more detail about what each example is doing and when you might want to use that mode of operation.

# Execution

To run any example script, first edit the constants at the top of the script. The matrix-nio client will require your homeserver, user id and password to authenticate as you. Additionally, we require the id of the source room (i.e. the room that is to be indexed) and the destination room (i.e. the room where the index will be stored as messages). Optionally, you can tweak the number of messages to index and the maximum size of each individual document event (details below).

When you're satisfied with the script's constants, just run the script from the root directory (as a module).

```bash
# Inside matrix-encrypted-search directory
# With an activated virtual environment
python -m examples.basic_index
```

# Explanation

## `basic_index`

**Algorithms used: Index, Storage, Search**<br />
**What it does: Indexes the latest N messages from a given room and searches through them**

For each example, the driver code can be found under the `main` method. Other methods are individual independent steps in the script. For this example, the steps are as follows:

1. **Login** using username and password, and sync client with current state of rooms
2. **Fetch N messages** from provided `SOURCE_ROOM`
3. **Create encrypted index** from messages, and then **upload** in chunks to `DESTINATION_ROOM`
4. For each query, **search** in the created index TODO

## `multiple_indices`
**Algorithms used: Index, Storage, Search**<br />
**What it does: Creates two indices for a room and searches through them together**

## `merging_indices`
**Algorithms used: Index, Storage, Search, Merge**<br />
**What it does: Creates two indices for a room, then merges them into a single index and searches through that**
