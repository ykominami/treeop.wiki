# demo/sitebrowserより
## class.db.php
## class.tree.php


## data.sql
テーブルtree_data
 id int
 nm varchar(255)

テーブルtree_struct
 id int
 lft int
 rgt int
 lvl int
 pid int
 pos int
## index.php
PHP部分
operation=analyze
 analyze
operation=get_node
 get_children
 $rslt
operation=get_content
 get_node
 $rslt
operation=create_node
 mk
 $rslt
operation=rename_node
 rn
 $rslt
operation=delete_node
 rm
 $rslt
operation=move_node
 mv
 $rslt
operation=copy_node
 cp

HTML部分
jstree
callbackはすべて利用可能
dataは(サーバに対して)get_node
プラグイン state dnd contextmenu wholerow

イベント
delete_node.jstree
 ?operation=delete_node
create_node.stree
 ?operation=create_node
rename_node.stree
 ?operation=rename_node
move_node.stree
 ?operation=move_node
copy_node.stree
 ?operation=copy_node
changed_node.stree
 ?operation=get_content&id=



