This pull request addresses the following issues:
When doing parseFloat(numAsString) and parseFloat(lastNumStr) on empty strings, it will return NaN. NaN !== NaN is true, so setState get called continuously when you first click on an input.

onValueChange does not get called when removing a '-' sign using backspace. This prevents the parent component from updating it's state to use the new value. If the number-format component value prop is tied to this state it will block the '-' sign from being removed.
