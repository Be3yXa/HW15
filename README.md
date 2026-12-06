~~~
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <locale.h>
#include <wchar.h>
#include <wctype.h>
#include <math.h>

#ifdef _WIN32
#include <io.h>
#include <fcntl.h>
#endif

int main(void) {
#ifdef _WIN32
    _setmode(_fileno(stdout), _O_U16TEXT);
    _setmode(_fileno(stdin), _O_U16TEXT);
    setlocale(LC_ALL, "Russian");
#else
    setlocale(LC_ALL, "");
#endif
    wchar_t str[1024];
    wchar_t target;
    wprintf(L"Введите предложение: ");
    if (fgetws(str, sizeof(str) / sizeof(wchar_t), stdin) == NULL) {
        return 1;
    }
    size_t len = wcslen(str);
    if (len > 0 && str[len - 1] == L'\n') {
        str[len - 1] = L'\0';
    }
    wprintf(L"Введите букву для удаления: ");
    if (wscanf(L" %lc", &target) != 1) {
        return 1;
    }
    wint_t target_lower = towlower(target);
    size_t write_idx = 0;
    for (size_t read_idx = 0; str[read_idx] != L'\0'; read_idx++) {
        if (towlower(str[read_idx]) != target_lower) {
            str[write_idx] = str[read_idx];
            write_idx++;
        }
    }
    str[write_idx] = L'\0';
    wprintf(L"Результат: %ls\n", str);
    return 0;
}
~~~
