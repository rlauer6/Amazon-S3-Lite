# Release Notes - Amazon-S3-Lite 1.5.0

This release can change one notification of a bucket and leave the others
alone. Existing methods have not changed.

These notes include 1.4.0 and 1.3.4, which had none.

## New in 1.5.0

### One notification at a time

S3 can only replace all of a bucket's notifications at once.
`put_bucket_notification_configuration` does that, so two programs that each
want a notification disconnect one another. These methods keep the others:

```perl
$s3->put_bucket_notification(
  $bucket,
  id         => 'resize-images',
  type       => 'lambda',
  lambda_arn => $function_arn,
  events     => 's3:ObjectCreated:*',
  filters    => { prefix => 'uploads/' },
);

$s3->delete_bucket_notification( $bucket, 'resize-images' );
```

- `put_bucket_notification` adds a notification, or replaces the one with the
  same `id`.
- `delete_bucket_notification` returns false if there is no such notification.
- Everything else is written back as it was, including notifications for SNS
  topics and the EventBridge setting.
- If the current notifications can't be read, nothing is written.
- To give a notification another `id`, use `replaces => ['old-id']`. It removes
  the old one in the same request. Otherwise AWS refuses the new one, because
  it overlaps with the old one.
- Prefixes and suffixes may have any character.
  `put_bucket_notification_configuration` does not escape them, so a prefix
  with an `&` does not work there.

AWS checks that the targets of *all* of the bucket's notifications exist when
you add one. If someone deleted a function but not its notification, delete
that notification first.

Don't change a bucket's notifications from two places at the same time.

## New in 1.4.0

### Lifecycle rules

```perl
# delete mail after 30 days
$s3->put_bucket_lifecycle_rule(
  $bucket,
  { ID         => 'expire-mail',
    Status     => 'Enabled',
    Filter     => { Prefix => 'incoming/' },
    Expiration => { Days   => 30 },
  }
);

$s3->delete_bucket_lifecycle_rule( $bucket, 'expire-mail' );
```

- These methods change one rule and keep the others.
- A rule has the same structure as in
  `aws s3api put-bucket-lifecycle-configuration`, so you can use everything
  that AWS supports.
- A rule must have a `Filter`, so that you can't expire a whole bucket by
  leaving it out.
- `get_bucket_lifecycle_configuration`, `put_bucket_lifecycle_configuration`
  and `delete_bucket_lifecycle_configuration` work on all of the rules.

## New in 1.3.4

- **Bucket tags:** `get_bucket_tagging`, `put_bucket_tagging` and
  `delete_bucket_tagging`. `put_bucket_tagging` replaces all of the tags.
  `create_bucket` has a `tags` option, which needs the `s3:TagResource`
  permission.
- **Versions:** `list_object_versions` lists the versions of the objects in a
  bucket and the delete markers.
- **Bucket owner:** `delete_bucket`, `list_objects_v2`, `list_object_versions`
  and the tag methods accept `expected_bucket_owner`. S3 refuses the request
  if another AWS account owns the bucket.

## Upgrading

Nothing to do. If you use `put_bucket_notification_configuration` on a bucket
that something else uses too, change to `put_bucket_notification`.
