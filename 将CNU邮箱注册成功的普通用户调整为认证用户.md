此功能尚未开发，所以用数据库脚本代替
```sql
USE `forum`;
UPDATE `flarum_users_groups`
    SET `group_id` = 5
    WHERE `group_id` = 6 AND `user_id` in (
        SELECT `id`
            FROM `flarum_users`
            WHERE `is_activated` = 1 AND email LIKE '%@cnu.edu.cn'
    );
```