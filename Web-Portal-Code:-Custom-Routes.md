In order to use any plugin-specific portal pages, you'll need to add the following to **app\custom_routes.jr**:

    router.route('search-spells');
    router.route('schools', { path: '/schools/:school'});
    router.route('spells', { path: '/spells'});

