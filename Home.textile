#!/bin/bash

# 用法: (base) qcraft@Chery-wanghui:~/qcraft$ bash ~/tools/common/backup_committer_files.sh /home/qcraft/usage/modify 'wanghui'
# 示例: ./backup_committer_files.sh /home/user/backup "Alice" "Bob"

if [ "$#" -lt 2 ]; then
    echo "Usage: $0 <backup_dir> <committer1> [committer2 ...]"
    exit 1
fi

BACKUP_DIR="$1"
shift
COMMITTERS=("$@")

echo "=============================="
echo "Git backup script start"
echo "Backup directory: $BACKUP_DIR"
echo "Committers: ${COMMITTERS[*]}"
echo "=============================="

# 创建备份目录
echo "[Step 1] Creating backup directory..."
mkdir -p "$BACKUP_DIR"

# 临时文件保存修改文件列表
TMP_FILE=$(mktemp)
echo "[Step 2] Collecting modified files from git log..."

# 遍历所有指定 committer
for committer in "${COMMITTERS[@]}"; do
    echo "  Processing committer: $committer"

    # 获取该 committer 的所有提交修改的文件及状态 (A=新增, M=修改, D=删除)
    git log --author="$committer" --name-status --pretty=format: | grep -v '^$' >> "$TMP_FILE"
done

# 去重（按文件路径去重，保留最后一次状态）
TMP_SORTED=$(mktemp)
awk '{print $2, $1}' "$TMP_FILE" | sort -u | awk '{print $2"\t"$1}' > "$TMP_SORTED"
mv "$TMP_SORTED" "$TMP_FILE"

TOTAL_FILES=$(wc -l < "$TMP_FILE")
echo "[Step 3] Total unique modified files: $TOTAL_FILES"

# 备份文件
echo "[Step 4] Backing up files..."
BACKUP_COUNT=0
while IFS=$'\t' read -r status file; do
    case "$status" in
        A) status_str="Added" ;;
        M) status_str="Modified" ;;
        D) status_str="Deleted" ;;
        *) status_str="Unknown" ;;
    esac

    if [ "$status" != "D" ] && [ -f "$file" ]; then
        dest="$BACKUP_DIR/$file"
        mkdir -p "$(dirname "$dest")"
        cp "$file" "$dest"
        echo "  [$status_str] $file -> $dest"
        ((BACKUP_COUNT++))
    else
        echo "  [$status_str] $file (skipped)"
    fi
done < "$TMP_FILE"

# 删除临时文件
rm "$TMP_FILE"

echo "=============================="
echo "Backup complete to $BACKUP_DIR"
echo "Total files processed: $TOTAL_FILES"
echo "Total files backed up: $BACKUP_COUNT"
echo "=============================="
