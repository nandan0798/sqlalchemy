.. change::
    :tags: bug, reflection, schema

    Fixed bug where reflecting a table with ``extend_existing=True`` onto a
    :class:`_schema.Table` that already declared equivalent indexes, unique
    constraints or check constraints (such as a declaratively mapped class,
    including via :class:`_ext.DeferredReflection`) would append duplicate
    copies of those items.  This in turn could raise an error at
    :meth:`_schema.MetaData.create_all` time, e.g. reporting that an index
    already exists.  Reflected indexes, unique constraints and check
    constraints that match an item already present on the table, by name or,
    for unnamed items, by definition, are now skipped rather than duplicated.
    The foreign key reflection path is unchanged.
