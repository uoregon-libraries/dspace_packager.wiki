```
{
"email":{"ind":0},
"title":{"ind":2},
"author":{"ind":1},
"advisor":{"ind":11},
"subject":{"ind":[4,8]},
"abstract":{"ind":3},
"filename":{"ind":9},
"description":{"ind":10, "method":"description"},
"issued":{"val":"2019"},
"rights":{"val":"Creative Commons BY-NC-ND 4.0-US"},
"publisher":{"val":"Department of Planning, Public Policy and Management, University of Oregon"},
"lang":{"val":"en_US"},
"type":{"val":"Terminal Project"}
}
```
Notes:
- keys must either reference dublin elements in helpers.py or explicitly be removed in set_metadata().
- "ind" refers to the column index in the metadata sheet
- "val" means the given value can be set on all records
- the method "description" should be defined in the project_methods.py for the given project.