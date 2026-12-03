# Freeing up space without losing a photo

[日本語](keep-freeing-space.ja.md) · [How it works](README.md)

Tethr Keep never removes a photo from the Photos library on trust.

Keep groups the library by the year the photos were taken. Choose a whole year or individual items.

1. **Copy.** Originals go to external storage, a paired NAS or Windows PC, or personal OneDrive. Keep encrypts originals on the iPhone before uploading to OneDrive; store the recovery key separately.
2. **Check the copies.** Before changing Photos, Keep checks the saved originals. Photos that no longer match the record or can't be handled safely are left alone. A copy-only destination never changes the Photos library.
3. **Make space.** On an eligible destination, choose whether to leave a lighter copy in Photos or remove the original without a replacement. When keeping a lighter copy, Keep makes it from the saved original. Keep does not empty Recently Deleted.
4. **Bring originals back.** Keep reads the archived originals and adds them back to Photos when you choose to restore.

Eligibility depends on the destination. A supported local APFS volume can be used to make space; other formats and direct SMB shares may only support copying. For a NAS or Windows PC, the paired storage agent checks the destination.
