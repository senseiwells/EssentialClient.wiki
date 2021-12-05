# Example Code

## Anvilling some Pickaxes

<img src="https://cdn.discordapp.com/attachments/474164964924588034/917142082752241684/ezgif.com-gif-maker.gif">

# Here are some Built-in Utils

## ListUtils

```kt
/**
 * Here are some utils for lists
 */

fun throwIfNot(value, type) {
    if (!value.instanceOf(type)) {
        throwRuntimeError("required %s found %s".formatted(type, value.getValueType()));
    }
}

return {
    // This returns a value at a random index in the list
    "random" : fun(list) {
        throwIfNot(list, "List");
        if (list.isEmpty()) {
            return null;
        }
        index = random(len(list));
        return list.getIndex(index);
    },
    // This returns a shuffled list
    "shuffle" : fun(list) {
        throwIfNot(list, "List");
        newList = [];
        foreach (value : list) {
            newList.insert(value, random(len(newList) + 1));
        }
        return newList;
    },
    // This returns a remapped list
    "remap" : fun(list, function) {
        throwIfNot(list, "List");
        throwIfNot(function, "Function");
        newList = [];
        foreach (value : list) {
            newList.append(function(value));
        }
        return newList;
    },
    // This returns a filtered list
    "filter" : fun(list, function) {
        throwIfNot(list, "List");
        throwIfNot(function, "Function");
        newList = [];
        foreach (value : list) {
            boolean = function(value);
            if (!boolean.instanceOf("Boolean")) {
                throwRuntimeError("Function should return boolean");
            }
            if (boolean) {
                newList.append(value);
            }
        }
        return newList;
    },
    // This returns a list with only unique values
    "unique" : fun(list) {
        throwIfNot(list, "List");
        newList = [];
        foreach (value : list) {
            if (!newList.contains(value)) {
                newList.append(value);
            }
        }
        return newList;
    },
    // This returns a list with values that are in both lists
    "similarities" : fun(list, otherList) {
        throwIfNot(list, "List");
        throwIfNot(otherList, "List");
        newList = [];
        foreach (value : list) {
            if (otherList.contains(value) && !newList.contains(value)) {
                newList.append(value);
            }
        }
        return newList;
    },
    // This return the first index of a value
    "index" : fun(list, value) {
        throwIfNot(list, "List");
        i = 0;
        while (i < len(list)) {
            if (list.getIndex(i) == value) {
                return i;
            }
            i++;
        }
        return -1;
    },
    // This returns all of the indexes for a value
    "indexes" : fun(list, value) {
        throwIfNot(list, "List");
        i = 0;
        indexes = [];
        while (i < len(list)) {
            if (list.getIndex(i) == value) {
                indexes.append(i);
            }
            i++;
        }
        return indexes;
    }
};
```

## NumberUtils

```kt
/**
 * Here are some utils for numbers
 */

fun throwIfNot(value, type) {
    if (!value.instanceOf(type)) {
        throwRuntimeError("required %s found %s".formatted(type, value.getValueType()));
    }
}

return {
    "sqrt" : fun(num) {
        throwIfNot(num, "Number");
        return num ^ 0.5;
    },
    "max" : fun(num1, num2) {
        throwIfNot(num1, "Number");
        throwIfNot(num2, "Number");
        if (num1 >= num2) {
            return num1;
        }
        return num2;
    },
    "min" : fun(num1, num2) {
        throwIfNot(num1, "Number");
        throwIfNot(num2, "Number");
        if (num1 <= num2) {
            return num1;
        }
        return num2;
    },
    "pi" : 3.141592659323589,
    "e" : 2.718281828459045
};
```

## StringUtils

```kt
/**
 * Here are some utils for strings
 */

fun throwIfNot(value, type) {
    if (!value.instanceOf(type)) {
        throwRuntimeError("required %s found %s".formatted(type, value.getValueType()));
    }
}

return {
    "getCharacter" : fun(string, index) {
        throwIfNot(string, "String");
        throwIfNot(index, "Number");
        sList = string.toList();
        return sList.getIndex(index);
    },
    "capitalise" : fun(string) {
        throwIfNot(string, "String");
        sList = string.toList();
        if (sList.isEmpty()) {
            return "";
        }
        newString = sList.getIndex(0).uppercase();
        i = 1;
        while (i < len(sList)) {
            newString = newString + sList.getIndex(i);
            i++;
        }
        return newString;
    },
    "trim" : fun(string) {
        throwIfNot(string, "String");
        return string.replaceAll("\\p{javaSpaceChar}[\\p{javaSpaceChar}s\\p{javaSpaceChar}]*\\p{javaSpaceChar}", " ");
    }
};
```