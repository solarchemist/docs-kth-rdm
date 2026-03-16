## About Communities

Communities are shared areas on KTH Data Repository where projects, institutions, domains, and conferences can curate and manage their digital research artefacts.

### About Communities

Your project, institution, department, domain, or conference can collaborate on KTH Data Repository using the communities feature, which serves as a shared area curated and managed by your team.

Each person always logs in to KTH Data Repository using their personal account. Only community creators can create a new community, see [Apply for a new community](./apply_new_community.md). Once the community is created, you can invite an unlimited number of people to your community. Each person is given a role that grants them different levels of access to the community and its records. A member of the community can hold one of the following roles:

| Roles      | Reader | Curator | Manager | Owner |
|-----------|--------|---------|---------|-------|
| **Can view files in restricted records** | ✅ | ✅ | ✅ | ✅ |
| **Can accept/decline submissions** | ❌ | ✅ | ✅ | ✅ |
| **Can edit records metadata** | ❌ | ✅ | ✅ | ✅ |
| **Can invite members** | ❌ | ❌ | ✅ | ✅ |
| **Can manage members** | ❌ | ❌ | ✅ | ✅ |
| **Can modify community settings** | ❌ | ❌ | ❌ | ✅ |
| **Can delete community** | ❌ | ❌ | ❌ | ❌ |

If a community manager needs to delete a community or change the identifier, [Contact us](mailto:researchdata@kth.se).

Any user on KTH Data Repository can submit records for inclusion in a community. The community curators are responsible for accepting or declining the submitted record and for curating the records in their community.


## Using a community to share records in a limited circle

Here we will discuss the implications for different methods of sharing sensitive datasets using the community feature.


### Case 1: a *restricted* community (which necessarily has *restricted* records)

+ Only the community members can even see that the community exists.
+ No datasets in the community can be shared publicly (think of the community-wide permission level
as setting the ceiling for all the records within it).
+ Any user invited into the community can view all the records within it (once you are in, you are in).


### Case 2: a *public* community with fully *restricted* records

Despite the sound of it, a public community with only *restricted* records
shared using the built-in "Share links" functionality of each record can actually
provide the community owner/manager with rather granular access control.

For example, consider the following case:

![Share access tab](/assets/images/communities-share-access-links-screenshot.png "Screenshot of Share access tab of a fictitious record")

Each link can be distributed to one or more people, but we strongly recommend you
maintain a 1:1 ratio to be able to revoke access without too much collateral damage.

Links can be created with one of three permission levels:

+ Can view restricted files of all versions of this record.
+ Can view drafts, restricted files, and comment on associated draft requests of all versions of this record.
+ Can edit drafts, view restricted files, and comment on associated draft requests of all versions of this record.

Additionally, they can have an expiration date (this is optional, but we recommend you set one).

By using *Share links* we can hand out access to a *specific* record,
~~as long as the community is not restricted (a restricted community precludes )~~
strike that, I must be misunderstanding something
