桌面飘雪 SnowTale Windows 版 1.0 第三方声明

一、内置音乐
程序里打包了 5 首圣诞曲，均由 Kevin MacLeod 创作（https://incompetech.com/），
按知识共享署名 4.0 国际许可（Creative Commons Attribution 4.0，CC BY 4.0）使用：
https://creativecommons.org/licenses/by/4.0/

- We Wish You a Merry Christmas
- Jingle Bells
- Deck the Halls B
- Silent Night
- Dance of the Sugar Plum Fairies

曲目文件来自原作 SnowTale 的仓库。Windows 版只去掉了 mp3 文件里的标签信息（为了让 Windows 自带的播放接口能打开），音频本身没有改动。
Music by Kevin MacLeod (incompetech.com), licensed under CC BY 4.0. ID3 tags were removed; the audio itself is unchanged.

二、原作素材
屏保背景图和程序图标来自原作 SnowTale（MIT 许可，见 LICENSE.txt）。

三、开源组件
1. Vortice.Windows（Vortice.Direct2D1 / Direct3D11 / DirectComposition / DXGI / DirectX 3.9.0，Vortice.Mathematics 2.1.0）
   https://github.com/amerkoleci/Vortice.Windows
   Copyright (c) Amer Koleci and Contributors，MIT 许可。
2. SharpGen.Runtime / SharpGen.Runtime.COM 2.4.2-beta（Vortice 依赖）
   https://github.com/SharpGenTools/SharpGenTools
   (c) 2010-2017 Alexandre Mutel, 2017-2023 Jeremy Koritzinsky, 2023-2024 Amer Koleci，MIT 许可。
3. .NET 8 运行库和 Windows 桌面运行库（打包在 exe 里），以及 System.Text.Json 等
   https://github.com/dotnet/runtime  https://github.com/dotnet/winforms
   Copyright (c) .NET Foundation and Contributors，MIT 许可。
   .NET 自带的第三方声明：https://github.com/dotnet/runtime/blob/main/THIRD-PARTY-NOTICES.TXT
4. Microsoft WebView2 SDK 1.0.4402.50（Microsoft.Web.WebView2）
   微软的 BSD 式许可，原文附在本文件末尾。程序运行时调用系统里装的 Microsoft Edge WebView2 运行库，运行库本身不在这个压缩包里。

上面 1 到 3 用的 MIT 许可原文：

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

----------------------------------------------------------------
Microsoft WebView2 SDK 许可原文：

Copyright (C) Microsoft Corporation. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * The name of Microsoft Corporation, or the names of its contributors 
may not be used to endorse or promote products derived from this
software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
