# 一些自的工具配置

## 安装字体

* Monaco Nerd Font

```shell
https://github.com/thep0y/monaco-nerd-font

# 下载字体
wget https://github.com/thep0y/monaco-nerd-font/releases/download/v0.2.1/MonacoNerdFont.zip 

# unzip 解压

# 全选安装字体
```

## Ghostty

* install ghostty

  - ubuntu

```shell
https://github.com/mkasberg/ghostty-ubuntu
```

  - macos

```shell
brew install --cask ghostty
```

* 热加载配置

```shell
Cmd+Shift+,
```

* 安装 Powerlevel10k 

  - Oh My Zsh 

```shell
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
```

  - 修改 ~/.zshrc

```shell
# 添加主题
ZSH_THEME="powerlevel10k/powerlevel10k"
```

  - 将 p10k.zsh 覆盖到配置


```shell
cp p10k.zsh ~/.p10k.zsh

```
