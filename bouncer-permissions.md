        Bouncer::allow('superadmin')->to('view-users'); // sa only
        Bouncer::allow('superadmin')->to('edit-users'); // sa only
        Bouncer::allow('superadmin')->to('ban-users'); // sa only

        Bouncer::allow('superadmin')->to('admin-profiles'); // sa/a only
        Bouncer::allow('superadmin')->to('confirm-profiles');
        Bouncer::allow('superadmin')->to('create-profiles');
        Bouncer::allow('superadmin')->to('edit-profiles');
        Bouncer::allow('superadmin')->to('delete-profiles');

        Bouncer::allow('superadmin')->to('admin-venues');
        Bouncer::allow('superadmin')->to('confirm-venues');
        Bouncer::allow('superadmin')->to('create-venues');
        Bouncer::allow('superadmin')->to('edit-venues');
        Bouncer::allow('superadmin')->to('delete-venues');

        Bouncer::allow('superadmin')->to('create-events');
        Bouncer::allow('superadmin')->to('edit-events');
        Bouncer::allow('superadmin')->to('delete-events');