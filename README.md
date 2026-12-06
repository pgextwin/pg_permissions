> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_permissions` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_permissions/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_permissions — Windows x64

pgextwin is the issuer for **unofficial Windows x64 builds** of [pg_permissions](https://github.com/cybertec-postgresql/pg_permissions), packaged from the official upstream source (`REL_1_6`, commit `bb0746ffc841e99396e912553be9e016b80ae264`). pg_permissions provides views and functions to review PostgreSQL object permissions and compare them against desired targets.

## Compatibility

Target PostgreSQL majors for this repository: **15–18** (`windows-x64`).

`pg_permissions` is a **SQL-only extension** (SQL `default_version = '1.6'`, upstream package version `1.6`) with no native DLL and no `shared_preload_libraries` requirement.

## Installation

1. Back up your installation and review the [upstream pg_permissions documentation](https://github.com/cybertec-postgresql/pg_permissions).
2. Extract the ZIP matching your PostgreSQL major and copy `share/extension/` contents (`pg_permissions.control` and `pg_permissions--*.sql`) into your PostgreSQL `share/extension/` directory.
3. Run `CREATE EXTENSION pg_permissions;` in each database that needs the extension.

## License

This is an independent, unofficial Windows package; see [LICENSE](LICENSE) for the upstream license notice.
