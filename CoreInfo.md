该文档记录 `llvmta` 工具的 `CoreInfo.json` 的文件说明

## 文件说明

该文件为运行过程中多核信息的描述文件，需要注意的是系统的核心数是由另一个命令行参数 `CoreNums` 所提供，而不是由该文件所提供，该文件只是为了描述每个核心的运行任务的信息以及较为简单的顺序关系

### 格式

正如其文件名，其为一 `json` 文件，一个可能的例子为

```json
[
    {
        "core": 0,
        "tasks": [
            {
                "function": "main"
            },
            {
                "function": "myloop"
            }
        ]
    },
    {
        "core": 1,
        "tasks": [
            {
                "function": "myloop"
            }
        ]
    }
]
```

整体为一个数组，数组中的每个元素为一个对象，对象中包含两个字段，`core` 为核心编号，`tasks` 为该核心上的任务列表，任务列表中的每个元素为一个对象，对象中包含一个字段 `function`，为该任务所对应的函数名

需要注意的是，`tasks` 数组中的任务是按照顺序执行的，即先执行 `tasks` 数组中的第一个任务，然后执行第二个，以此类推，直到执行完毕

`core` 字段中的编号是从 `0` 开始的，即 `0` 为第一个核心，`1` 为第二个核心，以此类推

### 对应代码

关于这部分的处理代码位于 `lib/LLVMPasses/TimingAnalysisMain.cpp`，大致如下

```cpp
void TimingAnalysisMain::parseCoreInfo(const std::string &fileName) {
  auto jsonfile = MemoryBuffer::getFile(fileName, true);
  if (!jsonfile) {
    fprintf(stderr, "Unable to open file %s, exit.", fileName.c_str());
    exit(1);
  }
  auto jsondata = json::parse(jsonfile.get()->getBuffer());
  if (!jsondata) {
    fprintf(stderr, "Unable to parse json file %s, exit.", fileName.c_str());
    exit(1);
  }

  json::Array *cores = jsondata->getAsArray();
  if (!cores) {
    fprintf(stderr, "File should be an array of cores, exit.",
            fileName.c_str());
    exit(1);
  }
  for (json::Value &e : *cores) {
    json::Object *obj = e.getAsObject();
    if (!obj) {
      fprintf(stderr, "Core info shoule be an object, exit.", fileName.c_str());
      exit(1);
    }
    int64_t core = obj->getInteger("core").getValue();

    json::Array *functions = obj->getArray("tasks");
    if (!functions) {
      fprintf(stderr, "Unable to get tasks for core %lu, exit.", core);
      exit(1);
    }

    for (json::Value &task : *functions) {
      auto taskName = task.getAsObject()->get("function")->getAsString();
      if (!taskName) {
        fprintf(stderr, "Unable to get task name for core %lu, exit.", core);
        exit(1);
      }
      mp[core].push(taskName.getValue().str());
    }
  }
}
```

### 错误处理

需要注意的是，`core` 在文件中并不需要严格的为一个正数，也不要严格的小于 `CoreNums` 的约束，文件仍然会被正常处理，但是这部分信息并不会在后面被使用，因为在最终使用这些信息的时候，我们对 `core` 是严格从 0 遍历到 `CoreNums - 1` 的，所以这部分不合法的信息并不会被使用