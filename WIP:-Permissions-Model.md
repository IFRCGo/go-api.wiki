# Current Implementation(as of May 2023): Overview
- Based on Django Permissions
- Current Permissions
   - Admin for [Country]
   - Admin for [Region]
   - IFRC Admin
   - Language [lang] string maintainer

   - DREF Admin for [Region]

   - PER admin for [Country]
   - PER core admin

- Current Groups
   - [Country] Country Admins
   - [Region]Regional Admins
   - IFRC Admins
   - Language Maintainers(can CRUD strings)

   - DREF Regional Admins

   - Country PER Admins
   - Regional PER Admins
   - PER core admins

- However, most of the groups are associated with a single permission, so having groups seems a bit redundant for now.

### Visibiliy options
Whether a user can view an entity is determined by the user's permissions and the entity's visibility options described below:
- **IFRC**: Only top tier IFRC members/dmins can view.
- **National Society**: Only National society members for a particular country or above can view.
- **Membership**: Only authenticated users or above can view.
- **Any(Public)**: Anyone can view.

### Entities with visibility options
- FieldReport
- Event, EventSnippet, SituationReport, Snippet, RegionSnippet
- Project, EmergencyProject
- RegionKeyFigure, CountryKeyFigure
- RegionSnippet
- CountrySnippet
- NiceDocument

### Publishable Entities
- DREF
- DREFOperationalUpdate
- DREFFinalReport

**NOTE:** These can be published only by regional admins.


### Description
- There are django management commands which will create user/group permissions other than model permissions. For example:
   - For each countries, there are permissions created for Admins.
   - Similar for regional admins.
   - Groups are created with Region/Country permissions. However, as it seems from `api/managements/commands/make_permissions.py`, there is a group for each country/region and has a single permission attached to it.
   - For languages, Language API level access permissions are created for each language, along with a group for Language maintainers(Admin Panel) is added who can CRUD language objects.
   - Similarly, for PER also there are permissions created. There's one permission for Core PER Admin.
- Most of the django based permissions are used in PER and Lang apps.
- This does not seem very scalable because we have to enumerate permissions for each entity and each country/each region.

### Update DREF Final Report
- **NOTE**: This logic is not being used. There are just Permission classes defined for these.
- Users with whom the final report is shared can update it.
- This doesn't seem very good. At a point, there is a for loop and for each iteration, database query is made.


# New model
## User Permissions
Permissions are the granular(atomic) level of actions(Example: create, view, delete, etc.) that can be performed on some entity/module(Example: Field Report, DREF, etc.).

Some of the modules and possible permissions are drafted below. These need to be discussed further.

### 1. DREF
  - View / Export
  - Create
  - Update
  - Publish
  - Approve

### 2. 3W
  - Create
  - Update
  - Delete

## Entity/Module Visibilities
These define who can view the entity. For example: one of the DREFs could only viewed by the members of National Society of Nepal.
  - **IFRC**: Only top tier IFRC members can view.
  - **National Society**: Only ImNational society members for a particular country or above can view.
  - **Authenticated**: Only authenticated users or above can view.
  - **Any(Public)**: Anyone can view.

## User Roles
- There will be static sets of user roles, each of which will also be statically associated with permissions.
- A user can have multiple roles and the user's permissions will be the union of permission values for all of the roles.
For example: A user can have a role `Regional DREF Coordinator` with permissions `(EDIT, VIEW)` for Asia and say the user also has another `National DREF` role with permissions `(DELETE, PUBLISH)` for Nepal. Then for some DREF in Nepal, the combined permissions of the user will be `(EDIT, VIEW, DELETE, PUBLISH)`.

## Country and Region Roles
- The roles will be associated with a user in a region or a country.
- If a user has some permissions for a region, then he/she will automatically have that permissions for a country within the region.

## Models Draft
```python
class BaseUserRole(models.Model):
    """
    Provides roles for different modules
    """
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    dref_role = models.PositiveSmallIntegerField(choices=DREFRoles.choices)
    three_w_role = models.PositiveSmallIntegerField(choices=ThreeWRoles.choices)
    # ... other module/entity specific roles

    is_ifrc_member = models.BooleanField(default=False)  # True means privileged IFRC role

    class Meta:
        abstract = True


class UserCountriesRole(BaseUserRole):
    # Empty countries means permissions for all the regions
    countries = models.ManyToManyField(Country, blank=True)


class UserRegionsRole(BaseUserRole):
    # Empty regions means permissions for all the regions
    regions = models.ManyToManyField(Region, blank=True)
```

## DREF Roles and Permissions Draft
```python
class DREFRoles(models.IntegerChoices):
    ADMIN = 0, "Admin"
    COORDINATOR = 100, "Coordinator"


@unique
class DREFPermissions(Enum):
    VIEW = auto()  # View can also export
    CREATE = auto()
    UPDATE = auto()
    DELETE = auto()
    PUBLISH = auto()
    APPROVE = auto()

    @staticmethod
    def get_for_role(role):
        # TODO: assign appropriate permissions and roles
        if role is None:
            return []
        if role == DREFRoles.ADMIN:
            return [
                DREFPermissions.VIEW,
                DREFPermissions.CREATE,
                DREFPermissions.UPDATE,
                DREFPermissions.DELETE,
            ]
        elif role == DREFRoles.COORDINATOR:
            return [
                DREFPermissions.VIEW,
                DREFPermissions.CREATE,
            ]
        return []
```